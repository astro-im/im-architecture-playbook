# 聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化](./assets-zh/cover-16x9.jpg)

> **TL;DR**：百亿级 5 年 IM 历史消息全放 SSD 数据库，成本与 B+Tree 性能都会双双崩盘。工业级落地方案是：**以 `conv_id` 为分片键 + `(conv_id, seq)` 聚簇索引保证单会话顺序 I/O**；按 **热（0~30天 SSD）/ 温（1月~1年 高压缩列存或 RocksDB）/ 冷（1~5年 对象存储 Parquet + 稀疏索引）** 三级分层降本 80%+；查询侧严禁 `OFFSET`，采用 **游标分页（`seq < cursor`）+ 透明瀑布流跨层回捞**。

---

## 一、 存储容量账本：为什么单靠 MySQL 扛不住 5 年？

以日均 5000 万条消息、单条（含索引与冗余）1KB 估算：
* 1 年原始增量 ≈ 18 TB；
* 5 年累计数据 ≈ **90 TB**（3 副本 + 索引膨胀后超过 **300 TB**）。

而真实 IM 业务的历史查询分布极度倾斜：**95% 的漫游请求落在最近 30 天内，1 年以上数据的查询占比不足 0.5%**。将全部历史数据存放在高性能 SSD 关系型数据库中，既浪费巨额硬件成本，又会导致 Buffer Pool 命中率骤降。

![5 年聊天记录存储架构：冷热分层 + 分库分表 + 漫游查询](./assets-zh/diagram-1.png)

---

## 二、 分库分表与索引设计：为什么必须是 `conv_id` + `(conv_id, seq)`？

### 1. 分片键选择对比
* **按 `msg_id` 分片**：查某个会话的历史列表会退化为全分片广播查询（Scatter-Gather），严禁使用。
* **按 `conv_id` 分片**：单聊固定为 `c2c:{min_uid}_{max_uid}`，群聊为 `grp:{group_id}`。同一会话的所有消息永远落在同一逻辑分片，历史漫游与补洞零跨库聚合。

### 2. 热层物理按月分表 DDL
为了避免清理过期热数据时执行 `DELETE` 导致长事务与表空间碎片，热层采用 **`conv_id` 哈希分库 + 按月物理分表**：

```sql
-- 表名规范：im_msg_{YYYYMM}_{shard_00..63}
CREATE TABLE im_msg_202604_07 (
  conv_id     VARCHAR(64) NOT NULL,
  seq         BIGINT NOT NULL,
  msg_id      BIGINT NOT NULL,
  sender_id   BIGINT NOT NULL,
  msg_type    SMALLINT NOT NULL,
  payload     MEDIUMBLOB NOT NULL,     -- Zstd 压缩 Protobuf
  created_at  BIGINT NOT NULL,
  PRIMARY KEY (conv_id, seq),          -- 聚簇索引：同一会话物理连续存储
  UNIQUE KEY uk_msg_id (msg_id)
) ENGINE=InnoDB ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8;
```

到期数据归档校验完毕后，直接 `DROP TABLE im_msg_202602_07`，毫秒级释放磁盘空间，对线上主库零抖动。

---

## 三、 热、温、冷三级分层架构详解

| 分层 | 数据周期 | 推荐存储引擎 | 典型 P99 延迟 | 压缩率 / 成本 |
| :--- | :--- | :--- | :--- | :--- |
| **Hot（热层）** | 最近 30 天 | Redis（最近 200 条）+ NVMe SSD MySQL/TiDB | `< 5ms` | 1x 基准 |
| **Warm（温层）** | 1 个月 ~ 1 年 | HBase / RocksDB / TiKV（Zstd 高压缩） | `15~30ms` | 成本降 ~60% |
| **Cold（冷层）** | 1 年 ~ 5 年 | S3 / OSS（Parquet / 自研块归档）+ 稀疏索引表 | `150~400ms` | 成本降 **90%+** |

### 冷层稀疏索引表设计
归档 Worker 将满 1 年的数据按 `(shard_id, month)` 排序打包为不可变归档块上传至 OSS，并在元数据表记录稀疏索引：

```sql
CREATE TABLE im_cold_archive_index (
  conv_id      VARCHAR(64) NOT NULL,
  min_seq      BIGINT NOT NULL,
  max_seq      BIGINT NOT NULL,
  oss_bucket   VARCHAR(64) NOT NULL,
  oss_key      VARCHAR(255) NOT NULL,
  byte_offset  BIGINT NOT NULL,        -- 支持 HTTP Range Read 局部读取
  byte_length  INT NOT NULL,
  PRIMARY KEY (conv_id, min_seq)
);
```

查询 3 年前的记录时，先查稀疏索引定位 `oss_key` 与 `[byte_offset, byte_offset + byte_length)`，通过单次 `Range Get` 精准拉取几十 KB 的压缩块解压返回，避免下载整个 GB 级归档文件。

---

## 四、 历史漫游查询：游标分页 + 透明瀑布回捞

### 1. 严禁 `LIMIT/OFFSET`，强制游标查询
```sql
SELECT seq, msg_id, sender_id, msg_type, payload, created_at
FROM im_msg_202604_07
WHERE conv_id = ? AND seq < ?
ORDER BY seq DESC
LIMIT 50;
```

### 2. 跨层瀑布流查询编排（Go 伪代码）
```go
func (s *HistoryService) QueryHistory(ctx context.Context, convID string, cursorSeq int64, limit int) ([]*Message, error) {
    // 0. 叠加用户级清空水位（clear_seq），无需修改不可变冷归档
    clearSeq := s.getClearWatermark(ctx, uidFromCtx(ctx), convID)
    if cursorSeq <= clearSeq {
        return nil, nil
    }

    var result []*Message
    cur := cursorSeq

    // 1. 优先查 Redis 热缓存 -> 2. 热层 DB -> 3. 温层 -> 4. 冷层 OSS Range Read
    for _, tier := range []StorageTier{s.redisTier, s.hotDBTier, s.warmTier, s.coldOSSTier} {
        if len(result) >= limit || cur <= clearSeq {
            break
        }
        need := limit - len(result)
        msgs, err := tier.FetchBefore(ctx, convID, cur, clearSeq, need)
        if err != nil {
            return nil, err
        }
        if len(msgs) > 0 {
            result = append(result, msgs...)
            cur = msgs[len(msgs)-1].Seq
        }
    }
    return result, nil
}
```

---

## 五、 工程避坑清单

1. **杜绝大表 `DELETE`**：热数据淘汰必须依赖按时间维度的物理分表 `DROP TABLE`。
2. **单方删除/清空记录用逻辑水位覆盖**：冷数据块保持 Immutable，用独立的 `user_conv_clear_watermark` 表在查询层裁剪 `seq > clear_seq`。
3. **冷回捞加短期缓存**：用户翻到 3 年前记录时大概率会反复上下滑动，把冷层 `Range Read` 解压出的块缓存到 Redis 10 分钟，防止重复触发对象存储请求。

---

**下一篇预告**：《单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由》——没有分布式锁，怎么在高并发集群下生成严格连续递增的会话 `seq`？欢迎关注。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
