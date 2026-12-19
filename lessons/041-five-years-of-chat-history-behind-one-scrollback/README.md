# 聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化

> **简体中文** | [English](./README.en.md) · [← 返回课程总目录](../../README.md)

![聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化](./assets/cover-16x9.jpg)

> **TL;DR**：日均 5000 万条、每条含索引 1KB，5 年约 912 亿条、90 TB，3 副本约 270 TB。匀速写入时一年以上约占 80% 字节，这是空间占比，不是降本 80%。设计上按热（0~30 天，按月分表）/ 温（31 天~1 年）/ 冷（1~5 年对象存储）划层，并用「95% 读取落在最近 30 天」做假设。查询用 `seq < cursor`。普通拉取目前是 PostgreSQL，热读在本地内存和 Redis；温层和冷层是 5 年保留设计，不是现网已经如此。

---

## 一、 存储容量账本：为什么单靠 MySQL 扛不住 5 年？

以日均 5000 万条、单条含索引 1KB 估算：
* 5 年约 **912 亿条**、**90 TB**；
* 3 副本约 **270 TB**。1KB 已含索引，不再把索引膨胀再加一次。

匀速写入时，最近 30 天约 1.6% 字节，第 31 天到满 1 年约 18%，一年以上约 **80%**。80% 是空间占比。

划层用的读取假设是：约 **95%** 落在最近 30 天，约 **4.5%** 落在一个月到一年，一年以上不到 **0.5%**。这不是某次线上统计。全放 SSD 时，旧数据会挤占 Buffer Pool。普通消息拉取目前走 PostgreSQL，热读在本地内存和 Redis。下文温层、冷层和按月分表是 5 年保留设计。

![5 年聊天记录存储架构：冷热分层 + 分库分表 + 漫游查询](./assets/diagram-1.png)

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
  PRIMARY KEY (conv_id, seq),          -- 聚簇：同一会话在叶子页上按 seq 相邻
  UNIQUE KEY uk_msg_id (msg_id)
) ENGINE=InnoDB ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8;
```

到期数据归档校验完毕后，直接 `DROP TABLE im_msg_202602_07`，毫秒级释放磁盘空间，对线上主库零抖动。

---

## 三、 热、温、冷三级分层架构详解

| 分层 | 数据周期 | 介质 | 延迟目标 | 字节占比（匀速） |
| :--- | :--- | :--- | :--- | :--- |
| **Hot** | 0 ~ 30 天 | Redis 最近 200 条 + 按月 NVMe 分表 | 热路径按 `< 5ms` 来做 | 约 1.6% |
| **Warm** | 31 天 ~ 1 年 | 压缩后的 LSM（RocksDB / TiKV 这一类） | 按 `15~30ms` 来做 | 约 18% |
| **Cold** | 1 ~ 5 年 | 对象存储不可变块 + 稀疏索引 | 一次 Range 读按 `100~500ms` 来做 | 约 80% |

延迟是设计目标，不是实测 P99。冷层能省多少，取决于对象存储和 SSD 的单价比。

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

    // FetchBefore 必须按 seq 降序返回。空结果不移动游标；短页用最老一条的 seq 接着问下一层。
    // 热层若跨月，先在同一分片上从新月表查到旧月表，再把游标交给温层。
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

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.en.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.md)
