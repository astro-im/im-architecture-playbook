# IM 架构实战全书 · 星轨IM（AstroIM）

> [English](./README.md) | **简体中文**

一套完整的中英双语（**简体中文 + English**）工业级即时通讯（IM）底层架构工程实战手册——全书共 **16 大合集、168 篇深度实战**（每篇均含高清架构原理图与封面），系统覆盖可靠消息、系统总体架构、接入与传输协议、消息写入与投递、数据与存储、集群路由、容量与故障恢复、多端同步、跨端 SDK、端到端加密（E2EE）、离线推送、安全治理、社群频道、实时音视频、AI 聊天助手与私有化商业交付。

> **中文官网与文档**：[https://cn.astro-talk.org/](https://cn.astro-talk.org/) · **英文官网**：[https://astro-talk.org/](https://astro-talk.org/) · **Web 体验端**：[https://web.astro-talk.org/](https://web.astro-talk.org/)  
> **DEV.to**：[dev.to/astroim](https://dev.to/astroim) · **Hashnode**：[astroim.hashnode.dev](https://astroim.hashnode.dev) · **YouTube**：[@AstroIM_dev](https://www.youtube.com/@AstroIM_dev) · **X**：[@Loecmc](https://x.com/Loecmc)

---

## 合集总览

| 合集 | 专题名称 | 篇数 |
| :---: | :--- | :---: |
| 01 | [合集 01 · IM 可靠消息工程实战](#合集-01--im-可靠消息工程实战) | 5 |
| 02 | [合集 02 · IM 系统总体架构](#合集-02--im-系统总体架构) | 6 |
| 03 | [合集 03 · 连接接入与传输协议](#合集-03--连接接入与传输协议) | 20 |
| 04 | [合集 04 · 消息写入引擎与投递](#合集-04--消息写入引擎与投递) | 9 |
| 05 | [合集 05 · 数据与存储架构](#合集-05--数据与存储架构) | 9 |
| 06 | [合集 06 · 集群路由与服务治理](#合集-06--集群路由与服务治理) | 11 |
| 07 | [合集 07 · 生产架构：容量、故障隔离与恢复](#合集-07--生产架构容量故障隔离与恢复) | 15 |
| 08 | [合集 08 · 会话与多端同步](#合集-08--会话与多端同步) | 10 |
| 09 | [合集 09 · 跨端 SDK 架构与集成](#合集-09--跨端-sdk-架构与集成) | 13 |
| 10 | [合集 10 · 端到端加密与密钥生命周期](#合集-10--端到端加密与密钥生命周期) | 7 |
| 11 | [合集 11 · 通知中心与离线推送](#合集-11--通知中心与离线推送) | 7 |
| 12 | [合集 12 · 身份、隐私与内容治理](#合集-12--身份隐私与内容治理) | 13 |
| 13 | [合集 13 · 群组、社群与频道](#合集-13--群组社群与频道) | 13 |
| 14 | [合集 14 · 富媒体与实时音视频](#合集-14--富媒体与实时音视频) | 10 |
| 15 | [合集 15 · AI 聊天助手架构](#合集-15--ai-聊天助手架构) | 10 |
| 16 | [合集 16 · 私有化部署、多租户与商业交付](#合集-16--私有化部署多租户与商业交付) | 10 |

---

## 全部课程目录

### 合集 01 · IM 可靠消息工程实战

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 001 | [IM 消息为什么会丢？拆解弱网下的 ACK 确认与可靠重传机制](./lessons/01-why-your-im-app-still-loses-messages-over/README.zh-CN.md) | [EN](./lessons/01-why-your-im-app-still-loses-messages-over/README.md) | 3 |
| 002 | [一重传就出现两条一样的消息？IM 幂等去重的工程实现](./lessons/02-why-retries-create-duplicate-chat-messages-and-how/README.zh-CN.md) | [EN](./lessons/02-why-retries-create-duplicate-chat-messages-and-how/README.md) | 2 |
| 003 | [为什么群里消息总乱序？单会话递增 seq 与多端时钟陷阱](./lessons/03-why-group-chat-messages-arrive-out-of-order/README.zh-CN.md) | [EN](./lessons/03-why-group-chat-messages-arrive-out-of-order/README.md) | 2 |
| 004 | [断网重连后怎么把漏掉的消息补齐？IM 历史补洞与连续尾部拉取](./lessons/04-a-chat-client-received-message-103-where-are/README.zh-CN.md) | [EN](./lessons/04-a-chat-client-received-message-103-where-are/README.md) | 2 |
| 005 | [手机、电脑同时在线，未读数和已读回执怎么不打架？](./lessons/05-one-read-position-for-a-phone-and-a/README.zh-CN.md) | [EN](./lessons/05-one-read-position-for-a-phone-and-a/README.md) | 2 |

### 合集 02 · IM 系统总体架构

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 006 | [A 手机发一句话，B 的手机和电脑分别经过哪些服务？](./lessons/006-why-one-chat-message-reaches-bob-s-desktop/README.zh-CN.md) | [EN](./lessons/006-why-one-chat-message-reaches-bob-s-desktop/README.md) | 1 |
| 007 | [为什么问入口、维持连接和处理消息要拆成三个职责？](./lessons/007-why-chat-discovery-gateways-and-message-writes-need/README.zh-CN.md) | [EN](./lessons/007-why-chat-discovery-gateways-and-message-writes-need/README.md) | 1 |
| 008 | [谁拥有消息正文，谁维护会话摘要和未读？](./lessons/008-why-a-recalled-message-can-linger-in-the/README.zh-CN.md) | [EN](./lessons/008-why-a-recalled-message-can-linger-in-the/README.md) | 1 |
| 009 | [单聊发一个人和群聊发一千人，从哪一步走上不同的路径？](./lessons/009-where-a-thousand-member-group-send-begins-to/README.zh-CN.md) | [EN](./lessons/009-where-a-thousand-member-group-send-begins-to/README.md) | 1 |
| 010 | [同一个“发送成功”，协议层、消息服务和对方设备各确认了什么？](./lessons/010-which-event-turns-a-group-message-into-sent/README.zh-CN.md) | [EN](./lessons/010-which-event-turns-a-group-message-into-sent/README.md) | 1 |
| 011 | [一个 IM 功能该拆成进程，还是留在共享库？](./lessons/011-should-the-shared-message-engine-run-inside-each/README.zh-CN.md) | [EN](./lessons/011-should-the-shared-message-engine-run-inside-each/README.md) | 1 |

### 合集 03 · 连接接入与传输协议

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 012 | [Web 扫码登录看着简单，为什么一上线就踩坑？状态机与未登录控制流隔离](./lessons/11-qr-sign-in-has-two-clients-and-one/README.zh-CN.md) | [EN](./lessons/11-qr-sign-in-has-two-clients-and-one/README.md) | 2 |
| 013 | [别再信 TCP Keepalive 了！移动端 IM 心跳策略与半开连接探活实战](./lessons/12-a-heartbeat-that-can-tell-when-a-mobile/README.zh-CN.md) | [EN](./lessons/12-a-heartbeat-that-can-tell-when-a-mobile/README.md) | 2 |
| 014 | [经过 Cloudflare、Caddy、HAProxy 后，IM 长连接怎么准确拿到客户端真实 IP？](./lessons/13-which-address-should-a-chat-gateway-use-behind/README.zh-CN.md) | [EN](./lessons/13-which-address-should-a-chat-gateway-use-behind/README.md) | 2 |
| 015 | [地铁切基站不掉线：移动端 IM 弱网重连、退避策略与无感续传](./lessons/14-reconnecting-on-a-train-takes-more-than-a/README.zh-CN.md) | [EN](./lessons/14-reconnecting-on-a-train-takes-more-than-a/README.md) | 2 |
| 016 | [IM 客户端如何扛住 DNS 劫持与弱网？HTTPDNS 与多源导航竞速实战](./lessons/016-a-fast-dns-answer-can-still-lose-the/README.zh-CN.md) | [EN](./lessons/016-a-fast-dns-answer-can-still-lose-the/README.md) | 2 |
| 017 | [同一入口怎么同时接 TCP / WebSocket / MQTT？IM 多协议智能连接路由拆解](./lessons/017-where-websocket-and-native-tcp-meet-in-a/README.zh-CN.md) | [EN](./lessons/017-where-websocket-and-native-tcp-meet-in-a/README.md) | 2 |
| 018 | [IM 连接为什么莫名其妙断了？DISCONNECT 归因体系与统一连接关闭状态机](./lessons/018-what-a-socket-close-can-tell-you-about/README.zh-CN.md) | [EN](./lessons/018-what-a-socket-close-can-tell-you-about/README.md) | 2 |
| 019 | [上线后改 IM 协议怎么不把老版本 App 搞崩？Protobuf 演进与兼容性避坑](./lessons/019-the-protobuf-message-parsed-why-is-the-old/README.zh-CN.md) | [EN](./lessons/019-the-protobuf-message-parsed-why-is-the-old/README.md) | 2 |
| 020 | [别再裸传密码连长连接了！IM 基于 SCRAM 的零明文挑战-响应认证实战](./lessons/020-a-scram-login-still-has-work-to-do/README.zh-CN.md) | [EN](./lessons/020-a-scram-login-still-has-work-to-do/README.md) | 2 |
| 021 | [手机断网还疯狂重试耗电？IM SDK “系统网络门禁”与连接状态机设计](./lessons/021-airplane-mode-should-stop-the-connector-s-clock/README.zh-CN.md) | [EN](./lessons/021-airplane-mode-should-stop-the-connector-s-clock/README.md) | 2 |
| 022 | [一个 ensureConnection 藏着多少坑？并发建连合并与连接“金标轨迹”自动化验收](./lessons/022-three-callers-one-connection-probe-three-deadlines/README.zh-CN.md) | [EN](./lessons/022-three-callers-one-connection-probe-three-deadlines/README.md) | 2 |
| 023 | [Token 过期瞬间并发发 10 条消息全失败？客户端无感刷新令牌与上下行调度](./lessons/023-refreshing-one-access-token-while-ten-requests-wait/README.zh-CN.md) | [EN](./lessons/023-refreshing-one-access-token-while-ten-requests-wait/README.md) | 2 |
| 024 | [同一条 MQTT 消息如何走 TCP 和 WebSocket？](./lessons/024-send-on-my-way-twice-and-compare-the/README.zh-CN.md) | [EN](./lessons/024-send-on-my-way-twice-and-compare-the/README.md) | 1 |
| 025 | [一次只读到半包，接收端怎样找到完整报文？](./lessons/025-a-tcp-read-can-end-halfway-through-the/README.zh-CN.md) | [EN](./lessons/025-a-tcp-read-can-end-halfway-through-the/README.md) | 1 |
| 026 | [同一 Topic 上并发三个请求，回包、推送和错误怎样分流？](./lessons/026-three-requests-share-an-mqtt-topic-which-caller/README.zh-CN.md) | [EN](./lessons/026-three-requests-share-an-mqtt-topic-which-caller/README.md) | 1 |
| 027 | [发送侧看见 PUBACK，接收方已经看到消息了吗？](./lessons/027-a-puback-arrived-why-did-the-chat-send/README.zh-CN.md) | [EN](./lessons/027-a-puback-arrived-why-did-the-chat-send/README.md) | 1 |
| 028 | [从入队到写出，哪个时钟决定请求超时？](./lessons/028-when-does-the-five-second-request-timeout-start/README.zh-CN.md) | [EN](./lessons/028-when-does-the-five-second-request-timeout-start/README.md) | 1 |
| 029 | [连接关闭后，一条消息究竟由哪一层重试？](./lessons/029-after-reconnect-who-owns-the-second-attempt/README.zh-CN.md) | [EN](./lessons/029-after-reconnect-who-owns-the-second-attempt/README.md) | 1 |
| 030 | [在线状态和多端通知为什么能共用一条下行链路？](./lessons/030-three-kinds-of-update-can-arrive-on-the/README.zh-CN.md) | [EN](./lessons/030-three-kinds-of-update-can-arrive-on-the/README.md) | 1 |
| 031 | [一份报文样本，如何交给 Java、JS、C++ 共同验收？](./lessons/031-one-mqtt-fixture-across-java-javascript-and-c/README.zh-CN.md) | [EN](./lessons/031-one-mqtt-fixture-across-java-javascript-and-c/README.md) | 1 |

### 合集 04 · 消息写入引擎与投递

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 032 | [IM 消息存储选型：读扩散 vs 写扩散，千人大群到底该怎么设计？](./lessons/15-when-a-group-chat-outgrows-the-per-user/README.zh-CN.md) | [EN](./lessons/15-when-a-group-chat-outgrows-the-per-user/README.md) | 2 |
| 033 | [千人水群刷屏怎么防 ACK 风暴？批量水位确认与消息合并下发](./lessons/033-a-client-that-has-seen-message-120-may/README.zh-CN.md) | [EN](./lessons/033-a-client-that-has-seen-message-120-may/README.md) | 2 |
| 034 | [把零散写库收口成一条流水线：IM 统一消息写入管道架构设计](./lessons/034-what-can-a-message-write-pipeline-actually-report/README.zh-CN.md) | [EN](./lessons/034-what-can-a-message-write-pipeline-actually-report/README.md) | 2 |
| 035 | [架构做减法的艺术：为什么我们砍掉了单聊 Fanout 抽象，改成单聊直转？](./lessons/035-one-direct-message-forward-can-reach-a-user/README.zh-CN.md) | [EN](./lessons/035-one-direct-message-forward-can-reach-a-user/README.md) | 2 |
| 036 | [IM 代码越写越像意大利面？把消息引擎抽离成独立模块的重构复盘](./lessons/036-a-shared-message-engine-jar-can-run-differently/README.zh-CN.md) | [EN](./lessons/036-a-shared-message-engine-jar-can-run-differently/README.md) | 2 |
| 037 | [一次发送有哪几个 ID？顺着一条消息找到去重键](./lessons/037-four-ids-to-follow-when-a-chat-send/README.zh-CN.md) | [EN](./lessons/037-four-ids-to-follow-when-a-chat-send/README.md) | 1 |
| 038 | [单聊和群聊怎样共用写入步骤，又在哪里分开？](./lessons/038-three-sends-reveal-where-direct-and-group-chat/README.zh-CN.md) | [EN](./lessons/038-three-sends-reveal-where-direct-and-group-chat/README.md) | 1 |
| 039 | [大群只发了一条消息，发送成功的回执究竟在哪一步返回？](./lessons/039-pause-the-database-worker-to-find-out-what/README.zh-CN.md) | [EN](./lessons/039-pause-the-database-worker-to-find-out-what/README.md) | 1 |
| 040 | [写入途中进程重启了，哪些消息能从 WAL 恢复？](./lessons/040-which-messages-can-an-application-write-ahead-log/README.zh-CN.md) | [EN](./lessons/040-which-messages-can-an-application-write-ahead-log/README.md) | 1 |

### 合集 05 · 数据与存储架构

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 041 | [聊天记录存 5 年：冷热数据分层、分库分表与历史漫游查询优化](./lessons/041-five-years-of-chat-history-behind-one-scrollback/README.zh-CN.md) | [EN](./lessons/041-five-years-of-chat-history-behind-one-scrollback/README.md) | 2 |
| 042 | [高吞吐 IM 消息防丢的最后一道墙：WAL 预写日志持久化引擎设计](./lessons/042-a-message-wal-has-two-positions-worth-recording/README.zh-CN.md) | [EN](./lessons/042-a-message-wal-has-two-positions-worth-recording/README.md) | 2 |
| 043 | [IM 高频热数据怎么缓存不踩一致性坑？多级缓存框架与 Redis Key 治理规范](./lessons/043-which-cache-returned-the-old-group-role/README.zh-CN.md) | [EN](./lessons/043-which-cache-returned-the-old-group-role/README.md) | 2 |
| 044 | [消息、会话和在线状态各存在哪里？](./lessons/044-one-chat-screen-three-different-kinds-of-state/README.zh-CN.md) | [EN](./lessons/044-one-chat-screen-three-different-kinds-of-state/README.md) | 1 |
| 045 | [进内存、入持久化队列、写入 PostgreSQL，哪一步可以恢复什么？](./lessons/045-the-send-ack-arrived-has-postgresql-committed-the/README.zh-CN.md) | [EN](./lessons/045-the-send-ack-arrived-has-postgresql-committed-the/README.md) | 1 |
| 046 | [缓存里只有最近几条，怎样从 Redis 和 PostgreSQL 拼出一页历史？](./lessons/046-building-a-four-message-page-when-the-cache/README.zh-CN.md) | [EN](./lessons/046-building-a-four-message-page-when-the-cache/README.md) | 1 |
| 047 | [消息序号和会话同步水位为什么要分开？](./lessons/047-why-deleting-a-conversation-needs-its-own-sync/README.zh-CN.md) | [EN](./lessons/047-why-deleting-a-conversation-needs-its-own-sync/README.md) | 1 |
| 048 | [跨进程写消息时如何租一段序号，节点退出时余号怎么办？](./lessons/048-returning-unused-message-numbers-after-another-node-has/README.zh-CN.md) | [EN](./lessons/048-returning-unused-message-numbers-after-another-node-has/README.md) | 1 |
| 049 | [数据库已经改了，哪些缓存和索引还要跟着更新？](./lessons/049-the-member-detail-updated-why-is-the-roster/README.zh-CN.md) | [EN](./lessons/049-the-member-detail-updated-why-is-the-roster/README.md) | 1 |

### 合集 06 · 集群路由与服务治理

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 050 | [单会话严格保序的幕后英雄：用 Actor 模型 / 一致性哈希做无锁路由](./lessons/050-one-writer-per-conversation-keeps-sequence-numbers-meaningful/README.zh-CN.md) | [EN](./lessons/050-one-writer-per-conversation-keeps-sequence-numbers-meaningful/README.md) | 2 |
| 051 | [跨机房与公网部署 Actor 集群踩坑记：Pekko 集群通信与成员事件订阅](./lessons/051-a-pekko-member-joined-the-second-site-why/README.zh-CN.md) | [EN](./lessons/051-a-pekko-member-joined-the-second-site-why/README.md) | 2 |
| 052 | [节点缩容或切机房怎么让 10 万长连接无感迁移？IM 连接路由重定向协议实战](./lessons/052-draining-a-gateway-without-losing-track-of-in/README.zh-CN.md) | [EN](./lessons/052-draining-a-gateway-without-losing-track-of-in/README.md) | 2 |
| 053 | [节点已是 Up，为什么群发还报“无可用实例”？](./lessons/053-every-node-is-up-where-did-the-group/README.zh-CN.md) | [EN](./lessons/053-every-node-is-up-where-did-the-group/README.md) | 1 |
| 054 | [种子、接入和业务进程如何启动，什么时候可以接流量？](./lessons/054-when-can-a-freshly-started-chat-cluster-take/README.zh-CN.md) | [EN](./lessons/054-when-can-a-freshly-started-chat-cluster-take/README.md) | 1 |
| 055 | [同一方法有多个副本，服务如何注册，回包如何找到原调用者？](./lessons/055-where-should-an-rpc-reply-go-after-a/README.zh-CN.md) | [EN](./lessons/055-where-should-an-rpc-reply-go-after-a/README.md) | 1 |
| 056 | [百万会话怎么分给有限个 Worker，一个任务抛错会怎样？](./lessons/056-what-happens-to-the-next-task-when-a/README.zh-CN.md) | [EN](./lessons/056-what-happens-to-the-next-task-when-a/README.md) | 1 |
| 057 | [群消息跨节点怎么批量投递，和服务内部订阅事件有何区别？](./lessons/057-a-group-message-has-recipients-its-internal-event/README.zh-CN.md) | [EN](./lessons/057-a-group-message-has-recipients-its-internal-event/README.md) | 1 |
| 058 | [同一用户连到不同节点，限流额度如何共用？](./lessons/058-giving-a-phone-and-a-desktop-one-shared/README.zh-CN.md) | [EN](./lessons/058-giving-a-phone-and-a-desktop-one-shared/README.md) | 1 |
| 059 | [如何分清业务容量不足、节点失联和监控采样超时？](./lessons/059-the-status-page-lost-a-row-did-the/README.zh-CN.md) | [EN](./lessons/059-the-status-page-lost-a-row-did-the/README.md) | 1 |
| 060 | [滚动升级时，旧节点怎样退群，新旧节点怎样互认？](./lessons/060-testing-both-directions-of-a-rolling-actor-cluster/README.zh-CN.md) | [EN](./lessons/060-testing-both-directions-of-a-rolling-actor-cluster/README.md) | 1 |

### 合集 07 · 生产架构：容量、故障隔离与恢复

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 061 | [IM 集群怎么观测才心里有底？核心延迟、连接数与压测指标拆解](./lessons/061-what-to-measure-while-a-chat-cluster-carries/README.zh-CN.md) | [EN](./lessons/061-what-to-measure-while-a-chat-cluster-carries/README.md) | 2 |
| 062 | [跑着跑着内存就爆了？IM 长连接泄漏排查与 Actor 生命周期治理实录](./lessons/062-following-the-references-a-disconnected-client-leaves-behind/README.zh-CN.md) | [EN](./lessons/062-following-the-references-a-disconnected-client-leaves-behind/README.md) | 2 |
| 063 | [单机十万长连接怎么调 JVM？堆内外内存配比、Worker 缓存与 ScyllaDB 选型](./lessons/063-budgeting-a-jvm-gateway-for-100-000-connections/README.zh-CN.md) | [EN](./lessons/063-budgeting-a-jvm-gateway-for-100-000-connections/README.md) | 2 |
| 064 | [IM 生产运维排障手册：一线高频事故的 10 个定位套路](./lessons/064-ten-checks-for-a-chat-message-that-never/README.zh-CN.md) | [EN](./lessons/064-ten-checks-for-a-chat-message-that-never/README.md) | 2 |
| 065 | [一条消息经过 8 个 Actor 怎么查丢在哪？IM 全链路消息追踪系统实战](./lessons/065-when-an-actor-span-disappears-from-a-message/README.zh-CN.md) | [EN](./lessons/065-when-an-actor-span-disappears-from-a-message/README.md) | 2 |
| 066 | [IM 生产可观测性落地：连接、存储与 Actor 队列积压的统一监控体系](./lessons/066-put-gateway-churn-mailbox-waits-and-database-writes/README.zh-CN.md) | [EN](./lessons/066-put-gateway-churn-mailbox-waits-and-database-writes/README.md) | 2 |
| 067 | [连接数、消息吞吐、成功率和端到端延迟，分别在哪个环节量？](./lessons/067-three-chat-messages-four-attempts-and-a-success/README.zh-CN.md) | [EN](./lessons/067-three-chat-messages-four-attempts-and-a-success/README.md) | 1 |
| 068 | [写入变慢时，先查连接、Actor 队列，还是数据库连接池？](./lessons/068-where-did-the-write-wait-timing-an-actor/README.zh-CN.md) | [EN](./lessons/068-where-did-the-write-wait-timing-an-actor/README.md) | 1 |
| 069 | [滚动扩容前，怎样把新旧进程一起算进 PostgreSQL 连接预算？](./lessons/069-the-postgresql-connections-a-rolling-deployment-borrows-twice/README.zh-CN.md) | [EN](./lessons/069-the-postgresql-connections-a-rolling-deployment-borrows-twice/README.md) | 1 |
| 070 | [丢了一条消息，怎样串起端侧、接入、业务和落库的记录？](./lessons/070-trace-a-missing-chat-message-without-searching-its/README.zh-CN.md) | [EN](./lessons/070-trace-a-missing-chat-message-without-searching-its/README.md) | 1 |
| 071 | [健康检查变绿，怎样证明双账号收发和历史补齐都已恢复？](./lessons/071-a-two-account-smoke-test-for-chat-recovery/README.zh-CN.md) | [EN](./lessons/071-a-two-account-smoke-test-for-chat-recovery/README.md) | 1 |
| 072 | [停一个业务副本和失去共享数据库，各会影响谁？](./lessons/072-losing-a-chat-replica-and-losing-its-database/README.zh-CN.md) | [EN](./lessons/072-losing-a-chat-replica-and-losing-its-database/README.md) | 1 |
| 073 | [为什么连接池监控的 WARN 和请求失败要写到不同日志？](./lessons/073-give-a-pool-sampler-and-a-failed-send/README.zh-CN.md) | [EN](./lessons/073-give-a-pool-sampler-and-a-failed-send/README.md) | 1 |
| 074 | [登录成功率怎么会有 200%？IM 压测的分母到底怎么算？](./lessons/074-what-a-200-login-success-rate-tells-you/README.zh-CN.md) | [EN](./lessons/074-what-a-200-login-success-rate-tells-you/README.md) | 1 |
| 075 | [SDK 业务失败和原生崩溃，怎么分开采集、关联排障？](./lessons/075-a-rejected-sdk-call-and-a-native-crash/README.zh-CN.md) | [EN](./lessons/075-a-rejected-sdk-call-and-a-native-crash/README.md) | 1 |

### 合集 08 · 会话与多端同步

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 076 | [客户端时间不准怎么办？IM 服务器时间校准、本机缓存管理与历史漫游范围控制](./lessons/076-which-clock-should-a-chat-bubble-trust/README.zh-CN.md) | [EN](./lessons/076-which-clock-should-a-chat-bubble-trust/README.md) | 2 |
| 077 | [消息发出去还能改？IM 编辑、撤回、引用、转发与多端删除的状态同步设计](./lessons/077-what-happens-to-message-18-after-someone-edits/README.zh-CN.md) | [EN](./lessons/077-what-happens-to-message-18-after-someone-edits/README.md) | 2 |
| 078 | [拉一个 500 人大群怎么不卡死？群聊会话关系批量建立与会话增量同步实战](./lessons/078-finding-the-missing-conversation-in-a-500-member/README.zh-CN.md) | [EN](./lessons/078-finding-the-missing-conversation-in-a-500-member/README.md) | 2 |
| 079 | [点“加载更早消息”为什么总翻不到底？本地快照缓存契约与服务端历史强拉策略](./lessons/079-when-a-short-cache-page-hides-older-messages/README.zh-CN.md) | [EN](./lessons/079-when-a-short-cache-page-hides-older-messages/README.md) | 2 |
| 080 | [临时群聊拿到正式 ID 后，类型、名称和未读怎样保住？](./lessons/080-keeping-a-group-chat-intact-when-its-permanent/README.zh-CN.md) | [EN](./lessons/080-keeping-a-group-chat-intact-when-its-permanent/README.md) | 1 |
| 081 | [正在输入、未发草稿和最后一条消息，各应保存在哪里？](./lessons/081-three-different-lifetimes-behind-a-chat-composer/README.zh-CN.md) | [EN](./lessons/081-three-different-lifetimes-behind-a-chat-composer/README.md) | 1 |
| 082 | [满屏都是待发消息，向上翻页该拿哪个游标？](./lessons/082-paging-backward-when-every-visible-message-is-still/README.zh-CN.md) | [EN](./lessons/082-paging-backward-when-every-visible-message-is-still/README.md) | 1 |
| 083 | [消息已撤回，刷新后为什么连已读双勾也消失？](./lessons/083-why-a-read-receipt-can-disappear-after-a/README.zh-CN.md) | [EN](./lessons/083-why-a-read-receipt-can-disappear-after-a/README.md) | 1 |
| 084 | [清缓存、删本机消息和撤回，各会改变哪些设备？](./lessons/084-clearing-a-photo-cache-deleting-local-history-and/README.zh-CN.md) | [EN](./lessons/084-clearing-a-photo-cache-deleting-local-history-and/README.md) | 1 |
| 085 | [会话删掉又来新消息，哪些历史应该恢复？](./lessons/085-a-conversation-comes-back-how-much-history-comes/README.zh-CN.md) | [EN](./lessons/085-a-conversation-comes-back-how-much-history-comes/README.md) | 1 |

### 合集 09 · 跨端 SDK 架构与集成

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 086 | [为什么很多 IM 团队死在多端 SDK 维护上？C++ 内核统一 Web/Flutter/移动端](./lessons/086-one-reconnect-bug-four-chat-sdks/README.zh-CN.md) | [EN](./lessons/086-one-reconnect-bug-four-chat-sdks/README.md) | 2 |
| 087 | [群里每秒刷 50 条消息界面就卡死？IM 客户端“运行时数据流 + 页面投影”架构](./lessons/087-why-does-another-chat-s-traffic-slow-down/README.zh-CN.md) | [EN](./lessons/087-why-does-another-chat-s-traffic-slow-down/README.md) | 2 |
| 088 | [换套 UI 不用重写 IM 逻辑：SDK 核心层、运行时分层与会话列表衍生计算](./lessons/088-an-unread-badge-you-can-keep-when-you/README.zh-CN.md) | [EN](./lessons/088-an-unread-badge-you-can-keep-when-you/README.md) | 2 |
| 089 | [Android 重连回调把线程栈打爆了？C++ IM SDK 栈溢出事故定位与根治复盘](./lessons/089-the-android-reconnect-crash-hiding-in-a-completion/README.zh-CN.md) | [EN](./lessons/089-the-android-reconnect-crash-hiding-in-a-completion/README.md) | 2 |
| 090 | [杀掉 App 重开怎么 0.2 秒秒开聊？C++ SDK 持久化登录与本地存储重连恢复设计](./lessons/090-a-cold-start-has-two-clocks-in-a/README.zh-CN.md) | [EN](./lessons/090-a-cold-start-has-two-clocks-in-a/README.md) | 2 |
| 091 | [一份 C++ 内核怎么同时编出 iOS / Android / macOS 产物？跨端构建与符号导出裁剪](./lessons/091-the-same-native-sdk-works-on-a-phone/README.zh-CN.md) | [EN](./lessons/091-the-same-native-sdk-works-on-a-phone/README.md) | 2 |
| 092 | [接入方拿到 SDK 后，怎样验通第一条真实消息？](./lessons/092-a-two-account-smoke-test-for-the-first/README.zh-CN.md) | [EN](./lessons/092-a-two-account-smoke-test-for-the-first/README.md) | 1 |
| 093 | [服务端明明回了译文，为什么 JS 层解出来却失败？](./lessons/093-the-translation-arrived-a-timestamp-broke-the-javascript/README.zh-CN.md) | [EN](./lessons/093-the-translation-arrived-a-timestamp-broke-the-javascript/README.md) | 1 |
| 094 | [Flutter 读到 C++ 会话快照，字符串该由谁释放？](./lessons/094-who-frees-the-group-name-in-a-flutter/README.zh-CN.md) | [EN](./lessons/094-who-frees-the-group-name-in-a-flutter/README.md) | 1 |
| 095 | [用户已经离开页面，晚到的回调应该交给谁？](./lessons/095-the-contact-saved-correctly-why-did-the-next/README.zh-CN.md) | [EN](./lessons/095-the-contact-saved-correctly-why-did-the-next/README.md) | 1 |
| 096 | [Java 的撤回接口返回 true，怎样确认请求真的发出去了？](./lessons/096-a-java-future-returned-true-for-a-recall/README.zh-CN.md) | [EN](./lessons/096-a-java-future-returned-true-for-a-recall/README.md) | 1 |
| 097 | [服务端升级了错误码，各端怎样认出同一个错误并正确翻译？](./lessons/097-a-recall-error-should-survive-a-language-switch/README.zh-CN.md) | [EN](./lessons/097-a-recall-error-should-survive-a-language-switch/README.md) | 1 |
| 098 | [版本号完全相同，怎样证明 App 里装的是这次构建的 SDK？](./lessons/098-which-native-sdk-did-the-app-load-if/README.zh-CN.md) | [EN](./lessons/098-which-native-sdk-did-the-app-load-if/README.md) | 1 |

### 合集 10 · 端到端加密与密钥生命周期

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 099 | [端到端加密（E2EE）到底防的是谁？从 TLS 到双棘轮的通俗拆解](./lessons/06-where-does-a-chat-message-become-readable/README.zh-CN.md) | [EN](./lessons/06-where-does-a-chat-message-become-readable/README.md) | 2 |
| 100 | [普通聊天与加密会话共存：为什么必须做独立会话 ID 与历史隔离？](./lessons/07-two-conversations-with-the-same-person-need-different/README.zh-CN.md) | [EN](./lessons/07-two-conversations-with-the-same-person-need-different/README.md) | 2 |
| 101 | [Android / iOS / C++ 跨端密文互解：Tink 与 AAD 绑定踩坑实录](./lessons/08-when-android-can-read-its-own-ciphertext-but/README.zh-CN.md) | [EN](./lessons/08-when-android-can-read-its-own-ciphertext-but/README.md) | 2 |
| 102 | [加密大文件断点续传怎么做？分片密文、防覆盖与 Range 边下边解](./lessons/09-resuming-an-encrypted-video-at-the-right-byte/README.zh-CN.md) | [EN](./lessons/09-resuming-an-encrypted-video-at-the-right-byte/README.md) | 2 |
| 103 | [消息都端到端加密了，手机锁屏通知栏的离线推送预览怎么防泄密？](./lessons/10-who-writes-the-lock-screen-preview-of-an/README.zh-CN.md) | [EN](./lessons/10-who-writes-the-lock-screen-preview-of-an/README.md) | 2 |
| 104 | [市面上总吹的“军用级双棘轮加密”到底指什么？拆穿营销话术，回归密码学真相](./lessons/104-turning-a-double-ratchet-claim-into-an-acceptance/README.zh-CN.md) | [EN](./lessons/104-turning-a-double-ratchet-claim-into-an-acceptance/README.md) | 2 |
| 105 | [Android 和 iOS 都重启了，加密会话怎么接着解？](./lessons/105-how-to-tell-whether-an-encrypted-session-survived/README.zh-CN.md) | [EN](./lessons/105-how-to-tell-whether-an-encrypted-session-survived/README.md) | 1 |

### 合集 11 · 通知中心与离线推送

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 106 | [App 退到后台怎么不漏消息？移动端后台本地通知与离线推送的防重配合](./lessons/106-why-a-dismissed-chat-alert-needs-a-database/README.zh-CN.md) | [EN](./lessons/106-why-a-dismissed-chat-alert-needs-a-database/README.md) | 2 |
| 107 | [IM 下行通道怎么设计才不乱？“L1 系统通知 + L2 业务透传”双层下行规范](./lessons/107-a-friend-request-takes-two-routes-through-a/README.zh-CN.md) | [EN](./lessons/107-a-friend-request-takes-two-routes-through-a/README.md) | 2 |
| 108 | [全员系统广播怎么发才不把集群打挂？多平台离线推送与广播架构设计](./lessons/108-how-many-devices-received-your-system-announcement/README.zh-CN.md) | [EN](./lessons/108-how-many-devices-received-your-system-announcement/README.md) | 2 |
| 109 | [好友申请和通知中心老是不同步？联系人“双通道通知”与跨服务错误关联设计](./lessons/109-three-ids-behind-a-friend-request/README.zh-CN.md) | [EN](./lessons/109-three-ids-behind-a-friend-request/README.md) | 2 |
| 110 | [手机换了登录账号，推送服务怎样把设备绑给正确的人？](./lessons/110-the-push-registration-left-behind-after-an-account/README.zh-CN.md) | [EN](./lessons/110-the-push-registration-left-behind-after-an-account/README.md) | 1 |
| 111 | [群已免打扰，什么情况下仍要记未读、保留提及或响铃？](./lessons/111-what-a-muted-group-actually-does-to-an/README.zh-CN.md) | [EN](./lessons/111-what-a-muted-group-actually-does-to-an/README.md) | 1 |
| 112 | [点击一条提及，怎么跳到原消息，又只清掉这一条提醒？](./lessons/112-opening-one-mention-should-leave-the-next-one/README.zh-CN.md) | [EN](./lessons/112-opening-one-mention-should-leave-the-next-one/README.md) | 1 |

### 合集 12 · 身份、隐私与内容治理

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 113 | [WebSocket 长连接防打爆：应对 CC 攻击与慢速连接耗尽的分级防护](./lessons/113-keeping-a-websocket-gateway-available-during-a-reconnect/README.zh-CN.md) | [EN](./lessons/113-keeping-a-websocket-gateway-available-during-a-reconnect/README.md) | 2 |
| 114 | [防短信轰炸与灰产批量注册：IM 注册登录链路的多维风控实战](./lessons/114-reserving-an-sms-send-before-it-costs-money/README.zh-CN.md) | [EN](./lessons/114-reserving-an-sms-send-before-it-costs-money/README.md) | 2 |
| 115 | [群聊被“炸群”刷屏怎么办？IM 消息洪峰限流、畸形包拦截与影子封禁](./lessons/115-a-busy-group-chat-should-still-let-you/README.zh-CN.md) | [EN](./lessons/115-a-busy-group-chat-should-still-let-you/README.md) | 2 |
| 116 | [IM 内容安全与合规应急：敏感词绕过对抗、先发后审与全端强撤回](./lessons/116-how-a-moderation-recall-reaches-the-phone-that/README.zh-CN.md) | [EN](./lessons/116-how-a-moderation-recall-reaches-the-phone-that/README.md) | 2 |
| 117 | [账号被盗、Token 泄露怎么紧急止损？IM 会话吊销与全端实时踢人架构](./lessons/117-signing-out-a-lost-device-takes-more-than/README.zh-CN.md) | [EN](./lessons/117-signing-out-a-lost-device-takes-more-than/README.md) | 2 |
| 118 | [那个小小的“在线绿点”为什么最耗资源？好友上下线推送、群成员在线与隐私开关](./lessons/118-who-gets-to-see-the-green-dot/README.zh-CN.md) | [EN](./lessons/118-who-gets-to-see-the-green-dot/README.md) | 2 |
| 119 | [百万并发聊天如何毫秒级过滤敏感词？AC 自动机 vs DFA 工程对比与热更新](./lessons/119-what-happens-to-chat-latency-when-the-keyword/README.zh-CN.md) | [EN](./lessons/119-what-happens-to-chat-latency-when-the-keyword/README.md) | 2 |
| 120 | [别再用 MD5 加盐存密码了！IM 密码安全存储、新设备登录校验与审计](./lessons/120-two-accounts-choose-the-same-password-how-does/README.zh-CN.md) | [EN](./lessons/120-two-accounts-choose-the-same-password-how-does/README.md) | 2 |
| 121 | [IM 运营治理底座：分级封禁体系、异常账号标记与全链路拦截设计](./lessons/121-a-moderator-lifted-the-mute-why-is-the/README.zh-CN.md) | [EN](./lessons/121-a-moderator-lifted-the-mute-why-is-the/README.md) | 2 |
| 122 | [用户注销账号，他在 100 个群里的聊天记录怎么处理？IM 注销与投诉闭环架构](./lessons/122-what-happens-to-a-group-message-after-its/README.zh-CN.md) | [EN](./lessons/122-what-happens-to-a-group-message-after-its/README.md) | 2 |
| 123 | [我删了对方，对方为什么还留着我？重新加回来要不要再审批？](./lessons/123-why-a-contact-can-still-see-you-after/README.zh-CN.md) | [EN](./lessons/123-why-a-contact-can-still-see-you-after/README.md) | 1 |
| 124 | [标签创建成功，为什么依然绑不上好友？](./lessons/124-the-tag-exists-why-is-it-missing-from/README.zh-CN.md) | [EN](./lessons/124-the-tag-exists-why-is-it-missing-from/README.md) | 1 |
| 125 | [关掉“陌生人可发消息”，服务端在哪一步执行这个设置？](./lessons/125-where-friends-only-messaging-takes-effect/README.zh-CN.md) | [EN](./lessons/125-where-friends-only-messaging-takes-effect/README.md) | 1 |

### 合集 13 · 群组、社群与频道

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 126 | [从普通群聊到类 Discord 社群：频道分类、私有频道与 RBAC 角色权限模型设计](./lessons/126-who-gets-the-on-call-channel-after-a/README.zh-CN.md) | [EN](./lessons/126-who-gets-the-on-call-channel-after-a/README.md) | 2 |
| 127 | [没加群也能看聊天？公开社群“访客只读预览”的架构隔离与防刷设计](./lessons/127-letting-a-visitor-read-a-community-before-joining/README.zh-CN.md) | [EN](./lessons/127-letting-a-visitor-read-a-community-before-joining/README.md) | 2 |
| 128 | [权限 Guard 把自己人拦在门外？复杂 IM 社群多入口鉴权踩坑复盘](./lessons/128-why-a-platform-administrator-could-sign-in-but/README.zh-CN.md) | [EN](./lessons/128-why-a-platform-administrator-could-sign-in-but/README.md) | 2 |
| 129 | [群二维码与好友邀请链接怎么防泄露？短码签发、作废重签与 H5 唤起闭环](./lessons/129-the-old-qr-code-still-opens-a-page/README.zh-CN.md) | [EN](./lessons/129-the-old-qr-code-still-opens-a-page/README.md) | 2 |
| 130 | [别让弱网点出 3 个一样的群！建群超时幂等、@我未读筛选与全文检索实现](./lessons/130-one-group-for-two-taps-on-create/README.zh-CN.md) | [EN](./lessons/130-one-group-for-two-taps-on-create/README.md) | 2 |
| 131 | [万人大群和超大型社群，怎么实时算出“在线人数”和“在线花名册”？](./lessons/131-why-an-online-count-of-200-can-yield/README.zh-CN.md) | [EN](./lessons/131-why-an-online-count-of-200-can-yield/README.md) | 2 |
| 132 | [百万级“超级群”和普通群有什么本质区别？IM 超级群与频道可见性架构全景拆解](./lessons/132-the-hundredth-eligible-reader-changes-how-a-channel/README.zh-CN.md) | [EN](./lessons/132-the-hundredth-eligible-reader-changes-how-a-channel/README.md) | 2 |
| 133 | [谁能看见这个频道，谁能进去发言？](./lessons/133-a-channel-can-be-visible-readable-and-closed/README.zh-CN.md) | [EN](./lessons/133-a-channel-can-be-visible-readable-and-closed/README.md) | 1 |
| 134 | [创建或加入途中社群停用，旧页面和邀请还有效吗？](./lessons/134-what-happens-to-an-open-form-when-a/README.zh-CN.md) | [EN](./lessons/134-what-happens-to-an-open-form-when-a/README.md) | 1 |
| 135 | [成员连续进出，成员页怎样跟上服务端名单？](./lessons/135-updating-a-member-directory-when-people-keep-joining/README.zh-CN.md) | [EN](./lessons/135-updating-a-member-directory-when-people-keep-joining/README.md) | 1 |
| 136 | [同一毫秒跨频道发了两条消息，搜索怎样稳定翻页？](./lessons/136-two-messages-one-millisecond-and-a-missing-search/README.zh-CN.md) | [EN](./lessons/136-two-messages-one-millisecond-and-a-missing-search/README.md) | 1 |
| 137 | [手机读了一个频道，电脑怎样只清对应频道的未读？](./lessons/137-a-read-receipt-should-clear-the-right-badge/README.zh-CN.md) | [EN](./lessons/137-a-read-receipt-should-clear-the-right-badge/README.md) | 1 |
| 138 | [帖子关闭或用户退出频道，评论、通知和收藏该怎样收尾？](./lessons/138-closing-a-discussion-while-a-comment-is-in/README.zh-CN.md) | [EN](./lessons/138-closing-a-discussion-while-a-comment-is-in/README.md) | 1 |

### 合集 14 · 富媒体与实时音视频

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 139 | [发一条语音消息有多难？从录制压缩、协议升级到双端弱网播放的全链路设计](./lessons/139-a-two-second-voice-note-from-the-microphone/README.zh-CN.md) | [EN](./lessons/139-a-two-second-voice-note-from-the-microphone/README.md) | 2 |
| 140 | [类 Discord 实时语音房怎么设计？房间信令状态机、画面共享与全员静音控制](./lessons/140-leaving-a-voice-room-takes-two-exits/README.zh-CN.md) | [EN](./lessons/140-leaving-a-voice-room-takes-two-exits/README.md) | 2 |
| 141 | [一对一音视频通话信令全解：呼叫、响铃、占线、超时挂断与多端接听冲突](./lessons/141-when-a-phone-and-a-laptop-answer-the/README.zh-CN.md) | [EN](./lessons/141-when-a-phone-and-a-laptop-answer-the/README.md) | 2 |
| 142 | [IM 富媒体消息工程：图片/文件/位置多形态扩展、允许格式动态下发与自动下载策略](./lessons/142-when-the-file-picker-accepts-a-file-the/README.zh-CN.md) | [EN](./lessons/142-when-the-file-picker-accepts-a-file-the/README.md) | 2 |
| 143 | [不想被单一云厂商绑死？IM 短信通道与音视频 RTC 通道的多供应商通用化抽象](./lessons/143-change-the-rtc-provider-between-the-two-credential/README.zh-CN.md) | [EN](./lessons/143-change-the-rtc-provider-between-the-two-credential/README.md) | 2 |
| 144 | [聊天文件下载完了，为什么还不能提示“已保存”？](./lessons/144-what-the-save-button-can-promise-at-100/README.zh-CN.md) | [EN](./lessons/144-what-the-save-button-can-promise-at-100/README.md) | 1 |
| 145 | [聊天附件为什么不通过 IM 长连接传？](./lessons/145-why-the-attachment-s-url-can-exist-before/README.zh-CN.md) | [EN](./lessons/145-why-the-attachment-s-url-can-exist-before/README.md) | 1 |
| 146 | [后台显示对象存储配置已保存，怎么确认真的能写能删？](./lessons/146-a-storage-test-that-catches-a-bucket-you/README.zh-CN.md) | [EN](./lessons/146-a-storage-test-that-catches-a-bucket-you/README.md) | 1 |
| 147 | [用户已经退出语音房，麦克风授权迟到才成功，谁负责释放？](./lessons/147-who-owns-a-microphone-stream-that-arrives-after/README.zh-CN.md) | [EN](./lessons/147-who-owns-a-microphone-stream-that-arrives-after/README.md) | 1 |
| 148 | [挂断后，聊天里那条“通话 3 分钟”是怎么补出来的？](./lessons/148-how-three-minutes-of-conversation-become-one-chat/README.zh-CN.md) | [EN](./lessons/148-how-three-minutes-of-conversation-become-one-chat/README.md) | 1 |

### 合集 15 · AI 聊天助手架构

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 149 | [跨境聊天怎么做到“边聊边译”？IM 实时消息翻译模块架构设计](./lessons/149-which-message-owns-a-late-translation/README.zh-CN.md) | [EN](./lessons/149-which-message-owns-a-late-translation/README.md) | 2 |
| 150 | [AI Agent 时代，为什么传统的 IM 架构已经不够用了？](./lessons/150-what-happens-to-an-agent-reply-when-the/README.zh-CN.md) | [EN](./lessons/150-what-happens-to-an-agent-reply-when-the/README.md) | 1 |
| 151 | [同一个助手进入不同频道，最终采用哪一套人设？](./lessons/151-why-does-the-assistant-call-itself-the-librarian/README.zh-CN.md) | [EN](./lessons/151-why-does-the-assistant-call-itself-the-librarian/README.md) | 1 |
| 152 | [聊天、摘要、改写三种请求，怎样选中各自的技能和模型？](./lessons/152-chat-works-so-why-can-t-the-same/README.zh-CN.md) | [EN](./lessons/152-chat-works-so-why-can-t-the-same/README.md) | 1 |
| 153 | [长对话怎样组装提示词，才不会把一轮问答截断？](./lessons/153-where-should-a-persona-reminder-go-in-a/README.zh-CN.md) | [EN](./lessons/153-where-should-a-persona-reminder-go-in-a/README.md) | 1 |
| 154 | [用户要求清空记忆，个人印象与群摘要里的痕迹怎样清理？](./lessons/154-what-should-clear-my-memory-remove-from-a/README.zh-CN.md) | [EN](./lessons/154-what-should-clear-my-memory-remove-from-a/README.md) | 1 |
| 155 | [同一份模型回复怎样拆成多条聊天气泡，又保持原意？](./lessons/155-the-fourth-sentence-belongs-in-the-third-bubble/README.zh-CN.md) | [EN](./lessons/155-the-fourth-sentence-belongs-in-the-third-bubble/README.md) | 1 |
| 156 | [模型要创建频道草案，怎样把自然语言变成可校验的结构？](./lessons/156-a-channel-draft-can-parse-successfully-and-still/README.zh-CN.md) | [EN](./lessons/156-a-channel-draft-can-parse-successfully-and-still/README.md) | 1 |
| 157 | [几百条未读怎么变成带原文出处的三条摘要？](./lessons/157-a-three-item-unread-summary-needs-a-source/README.zh-CN.md) | [EN](./lessons/157-a-three-item-unread-summary-needs-a-source/README.md) | 1 |
| 158 | [手机和电脑同时打开同一个 Agent，会话控制权怎么交接？](./lessons/158-a-phone-takes-over-an-agent-session-can/README.zh-CN.md) | [EN](./lessons/158-a-phone-takes-over-an-agent-session-can/README.md) | 1 |

### 合集 16 · 私有化部署、多租户与商业交付

| 编号 | 中文原版 | English | 原理图 |
| :---: | :--- | :---: | :---: |
| 159 | [公司要做私有化 IM：从零自研、买大厂云服务，还是独立部署？算一笔真实成本账](./lessons/159-what-does-it-cost-to-own-an-im/README.zh-CN.md) | [EN](./lessons/159-what-does-it-cost-to-own-an-im/README.md) | 2 |
| 160 | [政企与金融内网 IM 部署清单：数据不出内网、审计留痕与国密/加密合规](./lessons/160-an-acceptance-test-for-messaging-on-an-isolated/README.zh-CN.md) | [EN](./lessons/160-an-acceptance-test-for-messaging-on-an-isolated/README.md) | 2 |
| 161 | [IM / 社交类 App 中国大陆上架合规踩坑：备案、隐私清单、举报注销闭环实录](./lessons/161-testing-a-chat-app-before-a-mainland-china/README.zh-CN.md) | [EN](./lessons/161-testing-a-chat-app-before-a-mainland-china/README.md) | 2 |
| 162 | [私有化软件交付给客户，怎么防破解和超额使用？离线 License、SKU 与字节码保护](./lessons/162-what-an-offline-license-can-tell-a-self/README.zh-CN.md) | [EN](./lessons/162-what-an-offline-license-can-tell-a-self/README.md) | 2 |
| 163 | [一套 IM 底座怎么同时支撑 100 个独立租户 App？多应用隔离与动态配置下发](./lessons/163-testing-configuration-isolation-between-two-apps-on-the/README.zh-CN.md) | [EN](./lessons/163-testing-configuration-isolation-between-two-apps-on-the/README.md) | 2 |
| 164 | [私有化软件怎么把交付做成流水线？订阅、License、发行版与客户链路管理架构](./lessons/164-the-customer-renewed-which-license-is-the-installation/README.zh-CN.md) | [EN](./lessons/164-the-customer-renewed-which-license-is-the-installation/README.md) | 2 |
| 165 | [私有化 IM 只升级消息进程，失败后怎么退回？](./lessons/165-rolling-back-one-messaging-service-when-its-health/README.zh-CN.md) | [EN](./lessons/165-rolling-back-one-messaging-service-when-its-health/README.md) | 1 |
| 166 | [新客户首次安装和老客户升级，为什么要跑两套数据库脚本？](./lessons/166-one-target-schema-two-paths-to-get-there/README.zh-CN.md) | [EN](./lessons/166-one-target-schema-two-paths-to-get-there/README.md) | 1 |
| 167 | [后台新建了应用，为什么应该留在原应用？](./lessons/167-creating-app-b-while-an-administrator-is-still/README.zh-CN.md) | [EN](./lessons/167-creating-app-b-while-an-administrator-is-still/README.md) | 1 |
| 168 | [一页用户的好友数、群数、社群数，怎么跨三个服务批量查？](./lessons/168-how-many-calls-does-one-page-of-relationship/README.zh-CN.md) | [EN](./lessons/168-how-many-calls-does-one-page-of-relationship/README.md) | 1 |

---

## 关于星轨IM（AstroIM）

**星轨IM（AstroIM）** 是面向企业私有化部署的工业级即时通讯底座，聚焦严格消息保序、跨端端到端加密（E2EE）、弱网高可用与可控的私有化交付成本。

更多架构文档、部署指南与在线体验请访问 **[cn.astro-talk.org](https://cn.astro-talk.org/)**。
