# IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解](./assets-zh/cover-16x9.jpg)

> **TL;DR**：传统 Web 的平均响应时间和 HTTP 空接口压测对 IM 集群毫无意义。要让千万级 IM 上线心里有底，必须建立覆盖 **连接层、端到端延迟（P99/P999）、存储/队列水位、业务补洞率** 的 4 象限监控 + 真实端到端探针；并在压测阶段采用 **80% 静默保活 + 15% 单聊 + 5% 大群刷屏** 的真实配比，叠加 **网关强杀重连风暴 + 弱网混沌注入 + 最终一致性对账**。

---

## 一、 为什么监控大盘一片绿，用户却反馈聊天卡顿？

IM 是典型的有状态长连接 + 异步推送系统，最容易出现两类监控盲区：
1. **看平均值（Avg）掩盖长尾**：1000 万日活下，哪怕 99% 请求 20ms，剩下 1%（P99）高达 8 秒，就意味着 **10 万用户正在发不出消息**。
2. **只看上行接口耗时，不看端到端送达延迟**：消息写进 DB 只花了 5ms，但下游 MQ 堆积或推送网关微批队列阻塞了 3 秒，接收方依然体验极差。

![千万级 IM 集群可观测性全景：黄金指标与全链路压测模型](./assets-zh/diagram-1.png)

---

## 二、 IM 集群 4 象限黄金监控指标（Prometheus 落地参考）

### 1. 连接层指标（Gateway）
* `im_gateway_active_connections`：单机与集群实时在线长连接数；
* `im_gateway_conn_churn_rate`：每秒建连/断连速率（突刺直接预警机房抖动或重连风暴）；
* `im_gateway_tls_handshake_duration_ms`（P99 < 150ms）；
* 进程 RSS 内存与单连接平均内存开销（目标控制在 12~20KB/conn）。

### 2. 端到端延迟与可靠度（E2E Latency）
* `im_msg_persist_duration_ms`（上行落库 P50 / P99 / P999）；
* `im_msg_e2e_delivery_duration_ms`（从发送端发出到接收端落盘的端到端延迟，单聊 P99 < 80ms）；
* `im_client_ack_timeout_ratio`（ACK 超时率，红线 < 0.05%）。

### 3. 存储与队列水位（Storage & Actor）
* `im_actor_mailbox_depth`（热点会话 Actor 邮箱堆积深度，用于提前发现超级热群）；
* `im_mq_consumer_lag`（异步扇出 / 离线推送 MQ 堆积数，Lag > 5000 触发告警）；
* `im_hot_group_cache_hit_ratio`（大群 Redis 热缓存命中率，应 > 98%）。

### 4. 业务健康与全链路探针（Canary Probe）
* `im_gap_fill_request_ratio`（客户端补洞拉取占总消息下发比例：若突然从 0.3% 飙到 5%，说明线上存在隐蔽丢包或 `seq` 跳号）；
* **跨地域端到端拨测探针**：每 5 秒互发真实单聊/群聊探测包，直接度量用户体感延迟，比客服投诉早 3 分钟发现故障。

---

## 三、 千万级 IM 真实压测模型设计

### 1. 严禁只压 HTTP 发消息接口，必须模拟真实流量配比
| 角色分组 | 占比 | 模拟行为 | 压测核心目标 |
| :--- | :--- | :--- | :--- |
| **静默保活组** | **80%** | 维持长连接 + 30~60s 心跳 Ping/Pong | 验证单机 50 万长连内存、FD 与 `epoll` 调度开销 |
| **活跃单聊/小群组** | **15%** | 持续双向发消息 + 校验 `SERVER_ACK` / `CLIENT_ACK` | 验证写扩散、Actor 保序与端到端 P99 延迟 |
| **热点大群刷屏组** | **5%** | 集中涌入 1000~5000 人大群高频发消息 | 验证读扩散、微批合并下发、累计水位 ACK 与网卡出带宽 |

### 2. 必须执行的 3 项混沌演练（Chaos Engineering）
1. **重连风暴压测**：满载状态下直接 `kill -9` 一台承载 20 万连接的网关节点，验证客户端「随机抖动退避（Jittered Backoff）」重连曲线，确保鉴权服务与登录接口不被瞬间击穿。
2. **Actor 节点宕机漂移**：强杀一台逻辑节点，验证一致性哈希重映射、`max_seq` 从 DB 自动恢复耗时，确保无 `seq` 冲突。
3. **弱网丢包 + 最终一致性对账**：使用 `tc qdisc add dev eth0 root netem loss 10% delay 200ms` 注入恶劣弱网；压测结束后跑离线对账脚本，验证：**Sent 集合 == Received 集合（0 丢失、0 重复、0 乱序）**。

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

可观测性决定你出事时能不能 3 分钟定位根因，真实配比 + 混沌压测决定你上线前到底敢不敢把流量切进来。把 **4 象限黄金指标 + 端到端拨测 + 重连风暴演练** 固化进发布前门禁，千万级 IM 集群才能真正跑得稳、睡得香。

*(《千万级并发 IM 架构与存储演进》全 5 篇至此完结，感谢一路追更，欢迎收藏与评论交流！)*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
