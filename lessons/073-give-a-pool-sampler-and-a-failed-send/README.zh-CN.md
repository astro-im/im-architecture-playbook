# 为什么连接池监控的 WARN 和请求失败要写到不同日志？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![为什么连接池监控的 WARN 和请求失败要写到不同日志？](./assets-zh/cover-16x9.jpg)

**TL;DR** 业务与监控日志按分类输出。保持原始严重级别，监控采样的 ERROR 可观察，同时只出现在监控流。

![业务日志与周期监控通过各自 Logger 和 Appender 输出](./assets-zh/diagram-1.png)

## 检查 Logger 到文件的实际路由

存储池快照由 STORAGE_MONITOR 输出到 storage-monitor.log，连接与心跳等由 BROKER_MONITOR 输出到 broker-monitor.log。相应命名 Logger 配置专用 Appender 并关闭 additivity；单纯调整根 Logger 等级不能验证路由正确。

| 关注的状态 | 实现依赖或判据 | 排除的误判 |
| --- | --- | --- |
| 请求错误 | 业务文件或业务日志出口 | 不要吞实际用户请求的失败 |
| 采样异常 | 专用监控 Logger 与 Appender | ERROR 级别也不进业务日志 |
| 追查 | 同一时间窗关联异常趋势与请求样本 | 样本共时不等于互为因果 |

## 如何在测试环境复核

1. 在测试配置让采样器抛出一次受控异常。监控文件应出现一条 ERROR，并核对控制台、业务文件和业务错误文件中的对应事件数均为零。
2. 制造一条带匿名追踪号的业务拒绝。业务文件应留有相应结果和原始严重级别。告警采集方分别读取监控文件与业务文件，验证两类均可被查询。

## 可继续讨论的问题

- 周期采样需要附带业务 traceId 吗？
- 告警侧如何聚合两类指标而不重复翻倍？

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
