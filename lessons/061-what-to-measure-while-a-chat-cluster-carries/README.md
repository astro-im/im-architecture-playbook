# IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解

> **简体中文** | [English](./README.en.md) · [← 返回课程总目录](../../README.md)

![IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解](./assets/cover-16x9.jpg)

> **TL;DR**：平均值和只压 HTTP 发消息接口，都看不到长连接、扇出和重连。一起看连接、送达长尾、队列水位和补洞。80/15/5 是一组起始配比，权重按自己的流量改。单机目标 50 万连接时，按 16KB/连接约 8GB，按 12~20KB 约 6~10GB。强杀一台网关就按这 50 万的重连来看。弱网例子是 `loss 10% delay 200ms`。

---

## 一、 为什么监控大盘一片绿，用户却反馈聊天卡顿？

IM 是典型的有状态长连接 + 异步推送系统，最容易出现两类监控盲区：
1. **看平均值掩盖长尾**：大部分请求很快、尾部很慢时，平均值仍然好看。P99 是请求分布的尾部，不是「1% 的日活用户正在失败」。同样比例的慢请求，可能集中在少数人，也可能摊开。
2. **只看上行接口耗时，不看端到端送达延迟**：消息写进 DB 只花了 5ms，但下游 MQ 堆积或推送网关微批队列阻塞了 3 秒，接收方依然体验极差。

![千万级 IM 集群可观测性全景：黄金指标与全链路压测模型](./assets/diagram-1.png)

---

## 二、 IM 集群 4 象限黄金监控指标（Prometheus 落地参考）

### 1. 连接层指标（Gateway）
* `im_gateway_active_connections`：单机与集群实时在线长连接数；
* `im_gateway_conn_churn_rate`：每秒建连/断连速率（突刺直接预警机房抖动或重连风暴）；
* `im_gateway_tls_handshake_duration_ms`：握手耗时分位，告警线用自己的基线；
* 进程 RSS 与单连接内存。50 万连接按 16KB 约 8GB，按 12KB 约 6GB，按 20KB 约 10GB。先量再设告警。

### 2. 端到端延迟与可靠度（E2E Latency）
* `im_msg_persist_duration_ms`（上行落库 P50 / P99 / P999）；
* `im_msg_e2e_delivery_duration_ms`：发送端发出到接收端可见的延迟分位，告警线用自己的基线；
* `im_client_ack_timeout_ratio`：ACK 超时占比，告警线用自己的基线。

### 3. 存储与队列水位（Storage & Actor）
* `im_actor_mailbox_depth`（热点会话 Actor 邮箱堆积深度，用于提前发现超级热群）；
* `im_mq_consumer_lag`：看堆积是否持续变宽，绝对值按自己的消费能力定；
* `im_hot_group_cache_hit_ratio`：看命中率是否突然下降。

### 4. 业务健康与全链路探针（Canary Probe）
* `im_gap_fill_request_ratio`：补洞请求占下发的比例。突然升高比一个固定阈值更有用，例如从平时的水平跳到数倍；
* **拨测探针**：一对客户端定时互发单聊和群聊。跨地域先扣时钟差。探针变慢或丢消息就告警。

---

## 三、 压测起点：配比可改，HTTP 发消息接口不够

80/15/5 是起始权重，按自己要支撑的流量改。

| 角色分组 | 起始占比 | 模拟行为 | 想看到什么 |
| :--- | :--- | :--- | :--- |
| **静默保活组** | **80%** | 长连接 + 30~60s 心跳 | 单机 50 万连接时的 RSS、FD 和调度开销 |
| **活跃单聊/小群组** | **15%** | 双向发消息，并核对 ACK | 写扩散、单写者保序、送达长尾 |
| **热点大群刷屏组** | **5%** | 放进 1000~5000 人群里刷屏 | 读扩散、微批、水位 ACK、出网字节 |

### 2. 必须执行的 3 项混沌演练（Chaos Engineering）
1. **重连**：满载后 `kill -9` 一台网关。单机目标是 50 万连接，就按大约 50 万的重连看退避和鉴权尾延迟。
2. **逻辑节点**：强杀一台写者。新节点应从会话元数据恢复最大 seq，联合主键挡住重复序号。
3. **弱网例子**：`tc qdisc add dev eth0 root netem loss 10% delay 200ms`。10% 和 200ms 是一组参数。压完对账，通过标准是 0 丢失、0 重复、0 乱序。对账没跑，就不能说已经闭环。

---

## 四、 单机 50 万长连接 Linux 内核调优清单

```bash
# 文件描述符上限
ulimit -n 1048576

# TCP 连接队列，防止重连风暴期间 SYN 队列溢出
sysctl -w net.core.somaxconn=65535
sysctl -w net.ipv4.tcp_max_syn_backlog=65535
sysctl -w net.core.netdev_max_backlog=65535

# 收紧默认 TCP 缓冲区，防止百万连接耗尽内核内存
sysctl -w net.ipv4.tcp_rmem="4096 87380 4194304"
sysctl -w net.ipv4.tcp_wmem="4096 16384 4194304"

# 压测施压机端口扩展（单机多绑定辅助内网 IP 可突破 6 万连接上限）
sysctl -w net.ipv4.ip_local_port_range="1024 65535"

# 调大 conntrack 上限或网关直连关闭 nf_conntrack
sysctl -w net.netfilter.nf_conntrack_max=2097152
```

---

## 五、 总结

出事时要能顺着连接、送达长尾、队列水位和补洞把范围缩小。配比按自己的流量改，强杀和弱网要真的做，对账要通过再放量。

*(《千万级并发 IM 架构与存储演进》全 5 篇至此完结，感谢一路追更，欢迎收藏与评论交流！)*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.en.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.md)
