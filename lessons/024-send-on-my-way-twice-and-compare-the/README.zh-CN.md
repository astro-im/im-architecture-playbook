# 同一条 MQTT 消息如何走 TCP 和 WebSocket？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![同一条 MQTT 消息如何走 TCP 和 WebSocket？](./assets-zh/cover-16x9.jpg)

**TL;DR**　TCP 入口先给出字节流，WebSocket 入口先取二进制帧负载。后续可在 MQTT 报文及 Protobuf 对象两处对齐业务语义。

## 给测试留两份观测记录

输入一条虚构的聊天文本。在浏览器侧记录握手结束、二进制帧适配完成、MQTT 解码完成；原生端从 TCP 字节到 MQTT 解码开始记录。先比较结果类型和 Topic，再比较业务对象里的接收方、文本等语义字段。

若 MQTT 层已得到相同方法，某一端的文本却为空，应转向所用消息类型及负载解码。相反，若一端只出现握手事件，就还没到比较业务字段的时候。不同连接自行分配的包编号可以不同，两次请求各自的回包仍须能回到原调用。

![同一条 PUBLISH 经两种承载，测试断言放在哪里的原理图](./assets-zh/diagram-1.png)

## 对照用例与期望结果

| 场景 | 观测 | 判定 |
| --- | --- | --- |
| TCP 写入正常 PUBLISH | 读到 MQTT 类型、演示 Topic 和业务体 | 检查解码管道进入预期处理器 |
| WebSocket 发送二进制帧 | 先生成字节缓冲，后出现同一类别的 MQTT 结果 | 验证 WebSocket 处理结束后与 TCP 路径汇合 |
| 业务参数对照 | 解出来的文本与字段含义相同，外层报文编号可以不同 | 跨客户端对照应基于业务语义 |

## 可承接的讨论

- 如何从日志定位 WebSocket 适配和业务 Protobuf 解码是哪一步失败？
- 不同客户端进同一业务处理器时用哪些字段对照？
- 哪些 MQTT 特性需要在两个接入入口分别验？

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
