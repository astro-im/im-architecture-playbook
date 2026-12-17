# 千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发](./assets-zh/cover-16x9.jpg)

> **TL;DR**：千人大群每秒 100 条刷屏时，照搬单聊的“逐条推送 + 逐条 `CLIENT_ACK`”会引发 10 万级/秒的推送与 ACK 写入风暴，直接打爆网关 CPU 与存储层。工业级解法是：**下行按 30~50ms / 20 条双阈值做微批合并（Micro-batching）**，**上行改单条确认为连续最高水位累计确认（Contiguous Watermark ACK）**，配合 Redis Lua 单调推进 + 异步落库，将 ACK QPS 直接砍掉 99% 以上。

---

## 一、 算一笔账：ACK 风暴是怎么把网关打挂的？

假设一个 1000 人活跃大群出现抢红包刷屏（100 msg/s）：
* **下行推送**：`100 msg/s × 1000 online` = **100,000 次/秒** `write()` 系统调用；
* **上行 ACK**：若接收端每落盘 1 条回 1 个 `CLIENT_ACK` = **100,000 次/秒** 上行包 + 10 万次状态更新。

结果通常是：网关内核态上下文切换飙升 → 心跳响应超时 → 大面积假断线 → 客户端集体触发重连风暴，整个集群雪崩。

![千人水群防 ACK 风暴：消息合并下发 + 批量水位确认](./assets-zh/diagram-1.png)

---

## 二、 下行优化：网关侧微批合并（Micro-batching）

针对同一条长连接（`conn_id`），在网关发送协程中引入轻量的微批缓冲队列，满足以下**任一条件**立刻 Flush：
1. **时间窗口**：队首消息等待达到 `40ms`（人眼无感知，兼顾实时性）；
2. **条数上限**：缓冲队列达到 `20` 条；
3. **字节上限**：累计字节达到 `24KB`（配合 Zstd/LZ4 压缩，契合 TLS Record 尺寸）。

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
    ticker := time.NewTicker(40 * time.Millisecond)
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

**客户端联动收益**：收到 1 个 `PushBatchFrame` 后，客户端用 **1 次 SQLite 事务**批量插入 20 条记录并触发 **1 次 UI 刷新**，大幅降低主线程卡顿与磁盘 I/O。

---

## 三、 上行优化：累计水位确认（Watermark ACK）

借鉴 TCP 累计确认思想：**客户端不再按 `msg_id` 逐条回 ACK，而是按 `(conv_id, contiguous_max_seq)` 聚合上报连续最高水位。**

### 1. 客户端连续水位防空洞逻辑
这是最容易踩坑的点：**严禁直接上报收到的最大 `seq`，必须上报「无空洞的连续最高水位」**。
* 若本地已落盘 `101..114` 和 `116..120`（缺 `115`），此时 `contiguous_max_seq = 114`；
* 客户端只上报 `ack_seq = 114`，同时发起 `[115, 115]` 的精准补洞拉取；
* 补齐 `115` 后，连续水位自动跃迁至 `120`，在下一个防抖窗口（1s~2s）一次性上报 `ack_seq = 120`。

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

## 四、 优化效果量化对比（1000 人群 · 100 msg/s 刷屏）

| 指标 | 逐条推 + 逐条 ACK | 40ms 微批 + 2s 水位 ACK | 变化 |
| :--- | :--- | :--- | :--- |
| 下行帧速率 | 100,000 frames/s | ~5,000 frames/s | **-95%** |
| 上行 ACK 速率 | 100,000 req/s | ~500 req/s | **-99.5%** |
| DB 水位写 QPS | 100,000 QPS | 批量异步 < 50 QPS | **-99.9%** |
| 下行带宽占用 | 100% 基准 | ~38%（帧头归并 + LZ4） | **-62%** |

---

## 五、 工程实践要点总结

1. **高低优先级通道隔离**：单聊与强提醒信令绝不进微批队列，保证关键消息零额外等待。
2. **大群放弃服务端逐条重传**：读扩散大群在线只做微批 Best-Effort 推送，丢包全权交由客户端连续性校验 + 增量 `Pull` 补洞。
3. **退后台强制 Flush**：客户端监听 App 切后台/断网事件，第一时间把内存中未上报的水位 Flush 到服务端，避免重开 App 出现假未读红点。

---

**下一篇预告**：《聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化》——海量历史消息怎么存才既便宜又查得快？欢迎关注。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
