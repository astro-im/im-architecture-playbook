# 千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发

> **简体中文** | [English](./README.en.md) · [← 返回课程总目录](../../README.md)

![千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发](./assets/cover-16x9.jpg)

> **TL;DR**：千人大群每秒 100 条刷屏时，照搬单聊的“逐条推送 + 逐条 `CLIENT_ACK`”会在每个方向打出 10 万次/秒。下行按 **50ms / 20 条 / 24KB** 做微批，这个速率下 **50ms 窗口先触发**，帧数从 10 万降到 **2 万（↓80%）**。上行只报连续最高水位，**满 50 条先于 2 秒定时器**，ACK 从 10 万降到 **2,000（↓98%）**。Redis 只接受更高水位，数据库按脏集合异步刷。

---

## 一、 算一笔账：ACK 风暴是怎么把网关打挂的？

假设一个 1000 人活跃大群出现抢红包刷屏（100 msg/s）：
* **下行推送**：`100 msg/s × 1000 online` = **100,000 次/秒** `write()` 系统调用；
* **上行 ACK**：若接收端每落盘 1 条回 1 个 `CLIENT_ACK` = **100,000 次/秒** 上行包 + 10 万次状态更新。

结果通常是：网关内核态上下文切换飙升 → 心跳响应超时 → 大面积假断线 → 客户端集体触发重连风暴，整个集群雪崩。

![千人水群防 ACK 风暴：消息合并下发 + 批量水位确认](./assets/diagram-1.png)

---

## 二、 下行优化：网关侧微批合并（Micro-batching）

针对同一条长连接（`conn_id`），在网关发送协程中引入轻量的微批缓冲队列，满足以下**任一条件**立刻 Flush：
1. **时间窗口**：队首消息等待达到 `50ms`；
2. **条数上限**：缓冲队列达到 `20` 条；
3. **字节上限**：累计字节达到 `24KB`（超过约 1KB 再考虑 LZ4 / Zstd，贴近 TLS Record）。

在每秒 100 条时，50ms 内大约只有 5 条，凑不满 20 条，也到不了 24KB，**时间窗口先触发**。每人每秒 `1000 / 50 = 20` 帧，1000 条连接合计 **20,000 帧/秒**。

### 协议帧定义（Protobuf）
```protobuf
message PushBatchFrame {
  uint64 batch_seq          = 1;
  repeated MsgEnvelope msgs = 2; // 严格按 (conv_id, seq) 升序
  uint32 codec              = 3; // 0: none, 1: lz4, 2: zstd
}
```

### 网关侧微批发送伪代码（Go）
```go
func (c *ConnWriter) flushLoop() {
    ticker := time.NewTicker(50 * time.Millisecond)
    defer ticker.Stop()

    var batch []*MsgEnvelope
    var batchBytes int

    flush := func() {
        if len(batch) == 0 {
            return
        }
        frame := encodeBatchFrame(batch) // 超过 1KB 自动开启 LZ4 压缩
        _ = c.conn.WriteFrame(frame)
        batch = batch[:0]
        batchBytes = 0
    }

    for {
        select {
        case msg := <-c.highPriCh:
            // 单聊、@我、撤回信令零等待直通，绝不被水群阻塞
            _ = c.conn.WriteSingle(msg)
        case msg := <-c.batchCh:
            batch = append(batch, msg)
            batchBytes += len(msg.Payload)
            if len(batch) >= 20 || batchBytes >= 24*1024 {
                flush()
            }
        case <-ticker.C:
            flush()
        case <-c.closed:
            return
        }
    }
}
```

**客户端联动收益**：收到 1 个 `PushBatchFrame` 后，客户端用 **1 次 SQLite 事务**写入这一帧里的消息，再触发 **1 次 UI 刷新**。在本场景里一帧大约 5 条，不是凑满 20 条才发。

---

## 三、 上行优化：累计水位确认（Watermark ACK）

借鉴 TCP 累计确认思想：**客户端不再按 `msg_id` 逐条回 ACK，而是按 `(conv_id, contiguous_max_seq)` 聚合上报连续最高水位。**

### 1. 客户端连续水位防空洞逻辑
这是最容易踩坑的点：**严禁直接上报收到的最大 `seq`，必须上报「无空洞的连续最高水位」**。
* 若本地已落盘 `101..114` 和 `116..120`（缺 `115`），此时 `contiguous_max_seq = 114`；
* 客户端只上报 `ack_seq = 114`，同时发起 `[115, 115]` 的精准补洞拉取；
* 补齐 `115` 后，连续水位自动跃迁至 `120`。这批只有 20 条，不到 50 条阈值，所以在下一个防抖窗口（这里取 2s，可调 1s~3s）上报 `ack_seq = 120`。
* 刷屏例不是这条路径：每秒 100 条时，50 条约 0.5 秒攒满，**计数阈值先于定时器**。1000 个客户端合计约 **2,000 次/秒**。只有定时器时才是 `1000 / 2 = 500` 次/秒。容量按先触发的那一档估。

### 2. 服务端单调递增更新（Redis Lua 原子脚本）
网络包可能乱序到达，必须保证水位只增不减，并采用**写 Redis + 脏集合异步刷 DB** 的写回（Write-Behind）策略：

```lua
-- KEYS[1]: im:wm:{user_id}  (Hash: field=conv_id, value=ack_seq)
-- KEYS[2]: im:wm:dirty      (Set: 记录待刷盘的 user_id:conv_id)
-- ARGV[1]: conv_id
-- ARGV[2]: new_ack_seq
-- ARGV[3]: dirty_member
local cur = tonumber(redis.call('HGET', KEYS[1], ARGV[1]) or '0')
local incoming = tonumber(ARGV[2])
if incoming > cur then
    redis.call('HSET', KEYS[1], ARGV[1], incoming)
    redis.call('SADD', KEYS[2], ARGV[3])
    return 1
end
return 0
```

后台 Worker 每 30 秒消费 `im:wm:dirty`，按 `INSERT ... ON DUPLICATE KEY UPDATE ack_seq = GREATEST(ack_seq, VALUES(ack_seq))` 批量落盘 MySQL。

---

## 四、 按参数估算的数量级（1000 人 · 100 msg/s）

下表用第三节的触发条件直接计算，不是压测报告。微批最多再等一个 50ms 窗口，这是等待上限，不是端到端 P99。

| 指标 | 逐条推 + 逐条 ACK | 本场景先触发的条件 | 变化 |
| :--- | :--- | :--- | :--- |
| 下行帧速率 | 100,000 frames/s | 20,000 frames/s（50ms 窗口先触发） | **-80%** |
| 上行 ACK 速率 | 100,000 req/s | 2,000 req/s（满 50 条先触发） | **-98%** |
| Redis 水位写 | 100,000 次/s | 约 2,000 次/s | **-98%** |
| DB 水位写 | 跟着每条 ACK 同步写 | 脏集合每 30 秒批量刷，与在线包速分开 | 不再随刷屏线性涨 |

---

## 五、 工程实践要点总结

1. **高低优先级通道隔离**：单聊与强提醒信令绝不进微批队列，保证关键消息零额外等待。
2. **大群放弃服务端逐条重传**：读扩散大群在线只做微批 Best-Effort 推送，丢包全权交由客户端连续性校验 + 增量 `Pull` 补洞。
3. **退后台强制 Flush**：客户端监听 App 切后台/断网事件，第一时间把内存中未上报的水位 Flush 到服务端，避免重开 App 出现假未读红点。

---

**下一篇预告**：《聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化》——海量历史消息怎么存才既便宜又查得快？欢迎关注。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.en.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.md)
