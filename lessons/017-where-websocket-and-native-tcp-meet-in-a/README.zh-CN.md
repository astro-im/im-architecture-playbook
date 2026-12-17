# 同一入口怎么同时接 TCP / WebSocket / MQTT？IM 多协议智能连接路由拆解

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![同一入口怎么同时接 TCP / WebSocket / MQTT？IM 多协议智能连接路由拆解](./assets-zh/cover-16x9.jpg)

**TL;DR**　两个接入初始化器最终都进入 MQTT 处理阶段。浏览器要先经过 WebSocket 适配，握手完成、协议报文解码和业务会话就绪需要三份独立证据。

## 沿两个初始化器找同一个观测点

从原生端送一条正常 PUBLISH，观察 TcpServerInitializer 下的 MQTT 解码输出。浏览器则先完成 WebSocket 握手，WebSocketMqttCodec 取出二进制帧内容后，再观察 MqttDecoder 输出。两处比较类型和 Topic 时，已经坐在同一协议层。

两次请求各自使用自己的业务关联号。对照输出对象的类型、目标和方法，再看业务回包能否回到相应调用。若浏览器只有握手成功记录，应继续核对是否进了帧适配；若两边都已解出 PUBLISH，才有依据转向业务路由。监听端口按部署配置另查。

![TCP 与 WebSocket 共用 MQTT 处理器，怎么逐段验收的原理图](./assets-zh/diagram-1.png)

## 对照用例与期望结果

| 场景 | 观测 | 判定 |
| --- | --- | --- |
| 浏览器在 WebSocket 入口登录 | 保留承载建立、业务会话就绪两条记录 | 两个阶段均可独立复核 |
| 原生端在 TCP 入口登录 | 通过公共 MQTT 解析并进入认证处理 | 从 TCP 日志跟到同类业务结果 |
| 两边发同类业务请求 | 分别找到 PUBLISH、Topic 和业务回包 | 验证两条入口的业务行为能对照 |

## 可承接的讨论

- 业务接入成功时，你们日志里会记录哪几个阶段？
- 你如何从两类客户端拿到可对照的测试结果？
- 哪些差异归承载适配，哪些归业务解码？

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
