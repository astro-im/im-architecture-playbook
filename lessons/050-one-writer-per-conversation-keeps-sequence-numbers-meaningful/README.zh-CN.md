# 单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由](./assets-zh/cover-16x9.jpg)

> **TL;DR**：传统“无状态微服务 + 分布式锁 / Redis INCR”在热点群高并发下不仅锁竞争惨烈，还极易因线程调度/GC 导致“发号有序但落库乱序”的 seq 空洞。工业级千万并发 IM 的核心解法是：**接入层按 `conv_id` 一致性哈希路由 + 逻辑层单会话 Actor 单线程邮箱**——在内存中实现纳秒级无锁 `seq++` 与批量 Group Commit 落盘，并通过 **懒加载恢复 + Epoch 校验 + DB `(conv_id, seq)` 主键约束** 兜底扩缩容与脑裂容灾。

---

## 一、 为什么「无状态 + Redis INCR」做不好单会话严格保序？

很多团队早期用无状态服务写 IM 消息链路，常见写法是：`seq = redis.Incr("seq:" + convID)` → 写 DB → 推送。
在低并发下看似正常，但在高并发大群下会频发 3 类隐蔽 Bug：
1. **发号与落盘竞态导致 seq 空洞**：协程 A 拿到 `seq=101` 后发生 STW 或慢 SQL，协程 B 拿到 `seq=102` 先写库并推送。接收端收到 102 发现缺失 101，立刻触发无意义的补洞风暴。
2. **加分布式锁吞吐崩盘**：若为解决竞态给每个 `conv_id` 加 Redis 分布式锁，大群每秒 200 条消息时，多节点争抢同一把锁导致延迟飙升、连接池打满。
3. **无法跨请求合并落盘**：分散在多台无状态机器上的同一会话写入，无法做批量提交（Group Commit），MySQL IOPS 利用率极低。

![单会话无锁严格保序：一致性哈希路由 + Actor 单线程邮箱](./assets-zh/diagram-1.png)

---

## 二、 核心架构：一致性哈希路由 + Session Actor

### 1. 接入层：带虚拟节点的一致性哈希（Consistent Hashing）
* 网关根据 `conv_id` 计算 `xxhash64(conv_id)`，映射到一致性哈希环（每台逻辑节点分配 150~200 个虚拟节点，保证负载方差 < 5%）。
* **拓扑稳定时**：同一 `conv_id` 的所有上行消息、撤回指令、水位查询全部精准命中同一台逻辑节点。

### 2. 逻辑层：Session Actor 单线程邮箱
每台逻辑节点维护一个本地并发 Map：`map[conv_id]*SessionActor`。
* 每个活跃会话拥有一个独立协程与有界 Channel（Mailbox）；
* **零锁递增**：`curSeq++` 仅在 Actor 专属协程内读写，彻底告别 `Mutex` 和分布式锁；
* **天然 Group Commit**：当邮箱内堆积多条消息时，Actor 一次性 Drain 最多 32 条消息，连续分配 `seq` 并执行单次 `INSERT INTO im_msg VALUES (...), (...), (...)`，DB 写入吞吐直接翻 5~10 倍。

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

    // 冷启动恢复：从持久化层加载当前会话最大 seq
    maxSeq, err := a.repo.LoadMaxSeq(ctx, a.convID)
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
            // 空闲 10 分钟自动回收，避免内存泄漏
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
| **逻辑节点宕机** | 内存中的 `curSeq` 丢失 | 哈希环自动摘除节点，流量漂移到后继节点；新节点首次收到请求时从 DB `SELECT MAX(seq)` 懒加载恢复。 |
| **滚动发布 / 扩缩容** | 路由变更瞬间消息乱序 | 基于 Etcd 下发 `topology_epoch`；旧节点收到非归属会话时先排空邮箱，再返回 `REDIRECT` 引导网关重试新节点。 |
| **网络分区脑裂** | 新旧两节点同时生成相同 `seq` | **DB `PRIMARY KEY (conv_id, seq)` 作为终极 Fencing 铁壁**；冲突方捕获 `Duplicate Key` 后立即回滚自杀并交出归属权。 |
| **超级热点群打满单机** | 单个万人群拖垮同机其他会话 | 在一致性哈希之上叠加「热点 Pinning 路由表」，将超高 QPS 大群隔离调度至独立高配节点池。 |

---

## 五、 总结

一致性哈希 + Actor 模型并不是为了炫技，而是针对 IM **「按会话维度强有序、跨会话完全独立」** 这一业务特征量身定制的最优解。它用极简的单线程串行模型，同时解决了**无锁发号、严格保序、批量落盘**三大难题。

**下一篇（合集四收官）预告**：《IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解》——全套千万级 IM 架构上线前，如何构建可观测性体系与真实场景压测？欢迎关注。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
