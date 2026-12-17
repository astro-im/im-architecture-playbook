# IM 消息存储选型：读扩散 vs 写扩散，千人大群到底该怎么设计？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![IM 消息存储选型：读扩散 vs 写扩散，千人大群到底该怎么设计？](./assets-zh/cover-16x9.jpg)

> **TL;DR**：纯写扩散（User Inbox）读复杂度 `O(1)` 但千人大群写放大 `N` 倍，极易打爆数据库 TPS；纯读扩散（Group Timeline）写恒定 `O(1)` 但存在多群同步风暴与热点群读打穿风险。工业级千万并发 IM 的标准解法是：**消息正文与索引物理分离 + 200 人阈值动态混合架构 + 热点群 Redis 环形缓存 + 活跃成员按需推拉**。

---

## 一、 为什么小群跑得好好的，一到千人大群数据库就雪崩？

在 IM 系统早期，最直观的设计是给每个用户维护一张「收件箱（User Inbox）」表。A 给 B 发消息，往 A 和 B 的收件箱各写一条；10 人群发消息，往 10 个人的收件箱各写一条。

但当业务出现 2000 人甚至 5000 人大群时，一个红包或热点讨论引发每秒 100 条刷屏消息：
* **纯写扩散写入量** = `100 msg/s × 2000 members` = **200,000 行/秒** 数据库写入。
* 即使做了分库分表，跨分片扇出写入也会瞬间占满连接池、拉爆主从复制延迟（Replication Lag），进而引发整个 IM 集群雪崩。

要彻底解决这个问题，必须回到 IM 存储设计的最底层命题：**写扩散（Write Fanout） vs 读扩散（Read Fanout）**。

![IM 群聊消息扩散架构对比：写扩散 vs 读扩散 vs 混合分层](./assets-zh/diagram-1.png)

---

## 二、 核心模型深度对比

| 评估维度 | 写扩散 (Write Fanout / Inbox) | 读扩散 (Read Fanout / Timeline) | 混合分层架构 (Hybrid) |
| :--- | :--- | :--- | :--- |
| **写入复杂度** | `O(N)`，随群成员数线性恶化 | `O(1)`，恒定写 1 份群时间线 | 小群 `O(N)`，大群 `O(1)` |
| **多会话离线同步** | 极简：单条用户 Timeline 一次 `Pull` 拉齐 | 复杂：用户加 200 个群需聚合或多次拉取 | 双通道：小群走用户信箱，大群走水位摘要 + 按需拉 |
| **存储冗余度** | 索引冗余 `N` 份 | 无冗余（全局 1 份） | 可控（单聊/小群 `N` 小，大群无冗余） |
| **热群读瓶颈** | 无（读压力分散在各用户分片） | 严重（千人同读一个 `group_id`） | Redis ZSet 缓存最近 500 条 + SingleFlight 兜底 |
| **新成员查历史** | 需额外查群归档表 | 原生支持（按 `join_seq` 裁剪） | 原生支持 |

---

## 三、 工程落地：核心表结构与分片键设计

### 1. 铁律：正文与索引物理分离
无论采用哪种扩散模型，消息正文（`msg_content`）全局只落盘一份，绝不在收件箱里冗余存储消息体：

```sql
-- 消息正文表：按 conv_id 或 msg_id Hash 分库分表
CREATE TABLE msg_content (
  msg_id      BIGINT NOT NULL,
  conv_id     VARCHAR(64) NOT NULL,
  sender_id   BIGINT NOT NULL,
  msg_type    SMALLINT NOT NULL,
  payload     MEDIUMBLOB NOT NULL,  -- Zstd 压缩后的 Protobuf 二进制
  created_at  BIGINT NOT NULL,
  PRIMARY KEY (msg_id),
  KEY idx_conv_created (conv_id, created_at)
) ENGINE=InnoDB;

-- 写扩散用户信箱表：按 user_id 分库分表，行宽极窄（~40 Bytes）
CREATE TABLE user_inbox (
  user_id     BIGINT NOT NULL,
  sync_seq    BIGINT NOT NULL,      -- 用户维度的单调递增序号
  conv_id     VARCHAR(64) NOT NULL,
  msg_id      BIGINT NOT NULL,
  PRIMARY KEY (user_id, sync_seq)
) ENGINE=InnoDB;

-- 读扩散大群公共时间线表：按 group_id 分库分表
CREATE TABLE group_timeline (
  group_id    BIGINT NOT NULL,
  group_seq   BIGINT NOT NULL,      -- 群维度的单调递增序号
  msg_id      BIGINT NOT NULL,
  PRIMARY KEY (group_id, group_seq)
) ENGINE=InnoDB;
```

### 2. 混合路由与读扩散热群缓存（Go 伪代码示意）

```go
const FanoutThreshold = 200

func (s *MsgService) DispatchGroupMsg(ctx context.Context, msg *Message) error {
    // 1. 消息正文先落盘（全局唯一 1 份）
    if err := s.contentRepo.Insert(ctx, msg); err != nil {
        return err
    }

    memberCount := s.groupCache.GetMemberCount(msg.GroupID)
    if memberCount <= FanoutThreshold {
        // 小群：走写扩散（批量写入成员 user_inbox + 在线推送）
        return s.writeFanout(ctx, msg)
    }

    // 大群：走读扩散
    // 2.1 写 1 份群时间线（获取群内单调递增 group_seq）
    groupSeq, err := s.timelineRepo.Append(ctx, msg.GroupID, msg.MsgID)
    if err != nil {
        return err
    }

    // 2.2 写入 Redis 热点环形缓存（只保留最近 500 条，防止千人同拉打穿 DB）
    s.redis.ZAdd(ctx, fmt.Sprintf("im:grp:hot:%d", msg.GroupID), redis.Z{
        Score:  float64(groupSeq),
        Member: msg.MarshalLight(),
    })
    s.redis.ZRemRangeByRank(ctx, fmt.Sprintf("im:grp:hot:%d", msg.GroupID), 0, -501)

    // 2.3 仅向在线活跃成员推送轻通知或微批帧，潜水/离线成员零写放大
    return s.pushActiveMembers(ctx, msg.GroupID, groupSeq)
}
```

---

## 四、 大群同步优化：怎么避免客户端上线轮询 300 个群？

纯读扩散最大的槽点是“多群离线同步”。工程上通过 **「大群水位摘要（Digest）+ 懒加载（Lazy Pull）」** 彻底化解：

1. 客户端重连时，仅发送一次 `GetLargeGroupDigests(user_id)` 请求；
2. 服务端从 Redis 批量 `MGET` 该用户所在所有大群的 `latest_seq`（每个群仅 8 字节，300 个群不过 2.4KB）；
3. 客户端在本地对比 `latest_seq > local_seq`，在会话列表直接渲染红点和未读数（`latest_seq - local_seq`）；
4. **只有当用户真正点开某个大群聊天窗口时**，客户端才发起 `PullGroupMsgs(group_id, local_seq, limit=50)`，直接命中 Redis 热缓存返回。

这一招把重连瞬间的无效消息拉取流量直接砍掉 **85% 以上**。

---

## 五、 线上避坑清单

1. **模式无缝升级（小群变大群）**：当群人数跨过 200 阈值时，在群元数据中原子写入 `fanout_mode = READ` 与 `switch_seq`，并通过系统信令通知客户端切换拉取通道，避免边界消息漏拉。
2. **热群防击穿**：大群拉取接口必须加进程内 `singleflight.Group`，确保缓存偶发失效时，2000 个并发请求只有 1 个回源 DB。
3. **成员进退群权限裁剪**：大群时间线是公共的，查询时必须强校验成员的 `[join_seq, leave_seq]` 区间，防止新入群用户越权拉取入群前的敏感历史记录。

---

**下一篇预告**：《千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发》——存储层扛住了写放大，网关层怎么扛住每秒十万级的推送与 ACK 风暴？欢迎关注专栏。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
