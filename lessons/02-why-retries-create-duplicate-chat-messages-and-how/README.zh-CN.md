# 一重传就出现两条一样的消息？IM 幂等去重的工程实现

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![一重传就出现两条一样的消息？IM 幂等去重的工程实现](./assets-zh/cover-16x9.jpg)

> **TL;DR**：只要 IM 做了超时重传（At-Least-Once），消息重复就必然发生。彻底消灭重复消息必须靠**端到端双防线**：上行靠发送端固定 `client_msg_id` + 服务端「Redis 去重窗口 + DB 联合唯一索引」（重复请求返回原 `SERVER_ACK`，绝不报错）；下行靠接收端 SQLite 对 `server_msg_id / (conv_id, seq)` 做 `INSERT OR IGNORE` 幂等落盘。

---

## 一、 为什么会出现重复消息？

1. **上行重传重复**：服务端已落库，但 `SERVER_ACK` 在弱网丢失，客户端超时重发。
2. **下行重推 / Push-Pull 撞车**：接收方已落盘但 `CLIENT_ACK` 丢失导致服务端重推；或重连瞬间实时 `PUSH` 与增量 `PULL` 同时拿到同一条 `seq`。

![IM 端到端幂等去重双防线](./assets-zh/diagram-1.png)

---

## 二、 服务端上行幂等：Redis 热拦截 + DB 唯一索引兜底

核心前提：客户端发送前生成全局唯一 `client_msg_id`（建议 UUIDv7），**任何自动重传或用户手动点红色感叹号重发都必须复用同一个 `client_msg_id`**。

### 1. Redis 去重窗口（挡住 99.9% 的重传）
```text
Key:   im:dedup:{conv_id}:{sender_id}:{client_msg_id}
Value: {"server_msg_id": "m_90812", "seq": 105, "server_time": 1733500123000}
TTL:   24h
```
服务端处理逻辑伪代码：

```go
func HandleSendMsg(ctx context.Context, req *SendMsgReq) (*ServerAck, error) {
    dedupKey := fmt.Sprintf("im:dedup:%s:%s:%s", req.ConvID, req.SenderID, req.ClientMsgID)

    // 1. 先查 Redis 幂等缓存
    if cached, err := redis.Get(ctx, dedupKey); err == nil && cached != nil {
        // 命中重传：不写库、不重推，直接返回第一次成功的 ACK！
        return cached, nil
    }

    // 2. 分配会话递增 seq 并同步落库（带唯一索引兜底）
    ack, err := db.InsertMessageWithUniqueKey(ctx, req)
    if errors.Is(err, ErrDuplicateKey) {
        // 缓存过期/击穿时的冷兜底：查出原记录返回原 ACK
        return db.QueryAckByClientMsgID(ctx, req.ConvID, req.SenderID, req.ClientMsgID)
    }
    if err != nil {
        return nil, err
    }

    // 3. 写入 Redis 去重窗口，异步下发给接收方
    _ = redis.Set(ctx, dedupKey, ack, 24*time.Hour)
    asyncPushToReceivers(ack, req)
    return ack, nil
}
```

### 2. 数据库联合唯一索引
```sql
ALTER TABLE im_messages
  ADD CONSTRAINT uk_conv_sender_client_msg
  UNIQUE (conv_id, sender_id, client_msg_id);
```

> **核心原则**：重复提交必须返回**第一次成功的完整 `ServerAck`**，切忌返回 `409 Conflict` 导致客户端误判发送失败。

---

## 三、 接收端下行幂等：本地 SQLite 唯一约束

接收端本地表以 `server_msg_id`（及 `(conv_id, seq)`）建立唯一索引，落盘统一使用 `INSERT OR IGNORE`：

```sql
INSERT OR IGNORE INTO messages (server_msg_id, client_msg_id, conv_id, seq, payload)
VALUES (?, ?, ?, ?, ?);
```

* 若 `changes() == 1`：新消息，递增会话未读数并通知 UI；
* 若 `changes() == 0`：重复消息，**不加未读数、不刷新重复气泡，但照常回复 `CLIENT_ACK`** 结束服务端重试。

---

*本文为《IM 可靠消息工程实战》第 2 篇。下一篇将拆解「为什么群里消息总乱序？单会话递增 `seq` 与多端时钟陷阱」。*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
