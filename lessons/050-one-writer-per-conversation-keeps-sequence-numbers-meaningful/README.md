# 单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由

> **简体中文** | [English](./README.en.md) · [← 返回课程总目录](../../README.md)

![单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由](./assets/cover-16x9.jpg)

> **TL;DR**：无状态节点配分布式锁或 `Redis INCR` 时，同一个会话的发号要多一次跨网往返，而且先拿到的序号可能后落库。这里的设计是：**按 `conv_id` 一致性哈希，把会话交给单线程邮箱**。发号是内存递增，只合并邮箱里已经排着的消息（最多 32 条）。写入失败要把内存序号退回。换主时从会话元数据读已提交的最大 seq，并用 epoch 和 `PRIMARY KEY (conv_id, seq)` 挡住第二个写者。这不是某家产品的公开架构。

---

## 一、 为什么「无状态 + Redis INCR」做不好单会话严格保序？

很多团队早期用无状态服务写 IM 消息链路，常见写法是：`seq = redis.Incr("seq:" + convID)` → 写 DB → 推送。
在低并发下看似正常，但在高并发大群下会频发 3 类隐蔽 Bug：
1. **发号与落盘竞态导致 seq 空洞**：协程 A 拿到 `seq=101` 后发生 STW 或慢 SQL，协程 B 拿到 `seq=102` 先写库并推送。接收端收到 102 发现缺失 101，立刻触发无意义的补洞风暴。
2. **加分布式锁把同一个会话串成跨网往返**：大群每秒 200 条时，多台节点争抢同一把锁，每条消息都要多一次加锁往返。这里不估 CPU 百分比。
3. **无法跨请求合并落盘**：分散在多台无状态机器上的同一会话写入，无法做批量提交（Group Commit），MySQL IOPS 利用率极低。

![单会话无锁严格保序：一致性哈希路由 + Actor 单线程邮箱](./assets/diagram-1.png)

---

## 二、 核心架构：一致性哈希路由 + Session Actor

### 1. 接入层：带虚拟节点的一致性哈希（Consistent Hashing）
* 网关用 `hash(conv_id)` 映射到一致性哈希环。虚拟节点用来把许多会话摊开，例子里每台机器放 150 个。它不能保证负载方差一定小于 5%。
* **拓扑稳定时**：同一 `conv_id` 的上行、撤回和水位查询进同一台逻辑节点。扩容或分区会改变归属。

### 2. 逻辑层：Session Actor 单线程邮箱
每台逻辑节点维护一个本地并发 Map：`map[conv_id]*SessionActor`。
* 每个活跃会话拥有一个独立协程与有界 Channel（Mailbox）；
* **发号只在这个协程里递增**：不再为发号加分布式锁，也不再为发号多一次 Redis 往返。整条消息仍要等落库和推送。
* **只取已经在邮箱里的消息**：最多 32 条，一次 `BatchInsert`。不要空等凑批。每秒 200 条时，10ms 里大约 2 条；一次取出 15 条，表示邮箱已经落后大约 75ms。写入失败必须把 `curSeq` 退回本次起点。

---

## 三、 生产级 Go 实现核心骨架

```go
type SendTask struct {
    Msg         *Message
    AssignedSeq int64
    RespCh      chan error
}

type SessionActor struct {
    convID    string
    curSeq    int64
    mailbox   chan *SendTask
    repo      MessageRepo
    idleAfter time.Duration
    onEvict   func(convID string)
}

func (a *SessionActor) Run(ctx context.Context) {
    defer a.onEvict(a.convID)

    // 冷启动：从会话元数据读已提交的最大 seq。历史按月分表，不能 SELECT MAX 扫消息表
    maxSeq, err := a.repo.LoadCommittedMaxSeq(ctx, a.convID)
    if err != nil {
        a.failAllPending(err)
        return
    }
    a.curSeq = maxSeq

    timer := time.NewTimer(a.idleAfter)
    defer timer.Stop()

    for {
        select {
        case first := <-a.mailbox:
            if !timer.Stop() {
                select { case <-timer.C: default: }
            }
            timer.Reset(a.idleAfter)

            // 非阻塞批量拉取邮箱中已到达的其他任务（微批 Group Commit）
            batch := []*SendTask{first}
            for len(batch) < 32 {
                select {
                case next := <-a.mailbox:
                    batch = append(batch, next)
                default:
                    goto COMMIT
                }
            }

        COMMIT:
            startSeq := a.curSeq
            for _, t := range batch {
                a.curSeq++
                t.AssignedSeq = a.curSeq
                t.Msg.Seq = a.curSeq
            }

            if err := a.repo.BatchInsert(ctx, a.convID, batch); err != nil {
                a.curSeq = startSeq // 回滚内存水位
                if isDuplicateKeyErr(err) {
                    // 极端脑裂保护：重新从 DB 校对 max_seq 或退出让新主接管
                    return
                }
                for _, t := range batch {
                    t.RespCh <- err
                }
                continue
            }

            // 落盘成功，严格按序返回 ACK 并推送下游
            for _, t := range batch {
                t.RespCh <- nil
            }

        case <-timer.C:
            // 空闲超时后回收。10 分钟只是例子，不是容量结论
            return
        case <-ctx.Done():
            return
        }
    }
}
```

---

## 四、 容灾、扩缩容与防脑裂的 4 条底线

| 异常场景 | 潜在风险 | 工程兜底机制 |
| :--- | :--- | :--- |
| **逻辑节点宕机** | 内存中的 `curSeq` 丢失 | 流量改到后继节点。新节点先读会话元数据里已提交的最大 seq，再分配下一个。 |
| **滚动发布 / 扩缩容** | 路由变更瞬间消息乱序 | 基于 Etcd 下发 `topology_epoch`；旧节点收到非归属会话时先排空邮箱，再返回 `REDIRECT` 引导网关重试新节点。 |
| **网络分区脑裂** | 新旧两节点同时生成相同 `seq` | **DB `PRIMARY KEY (conv_id, seq)` 作为终极 Fencing 铁壁**；冲突方捕获 `Duplicate Key` 后立即回滚自杀并交出归属权。 |
| **超级热点群打满单机** | 一个会话的串行写者占满整台机器 | Pin 到独立节点。哈希环不能把同一个邮箱拆到多台机器上。 |

---

## 五、 总结

一致性哈希 + Actor 模型并不是为了炫技，而是针对 IM **「按会话维度强有序、跨会话完全独立」** 这一业务特征量身定制的最优解。它用极简的单线程串行模型，同时解决了**无锁发号、严格保序、批量落盘**三大难题。

**下一篇（合集四收官）预告**：《IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解》——全套千万级 IM 架构上线前，如何构建可观测性体系与真实场景压测？欢迎关注。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.en.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.md)
