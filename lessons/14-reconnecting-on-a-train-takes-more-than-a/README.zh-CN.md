# 地铁切基站不掉线：移动端 IM 弱网重连、退避策略与无感续传

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![地铁切基站不掉线：移动端 IM 弱网重连、退避策略与无感续传](./assets-zh/cover-16x9.jpg)

> 本文是《IM 接入层、扫码登录与弱网实战》系列第 4 篇（收官篇）。围绕移动端地铁隧道、电梯、Wi-Fi/5G 切换等典型弱网场景，系统拆解网络感知防抖、截断指数退避 + Full Jitter 防惊群、Session 快恢，以及基于 `local_seq` 的双向无感续传方案。

![封面图](./assets-zh/diagram-1.png)

## 一、 弱网重连最容易踩的 3 个工程深坑

在移动端 IM 开发中，最简陋的重连实现往往是 `onDisconnect -> sleep(1s) -> reconnect()`。这种写法在线上真实环境下至少会引发 3 类严重事故：

1. **重连雪崩（Thundering Herd / 惊群效应）**：接入网关重启或骨干网抖动导致数十万连接同时断开，客户端同步发起密集重连与 TLS 握手，把刚恢复的网关再次打垮，形成死循环。
2. **假死等待（退避未响应切网事件）**：手机在地下隧道断网 2 分钟，退避间隔已经拉长到 30 秒；走出地铁连上 5G 后，客户端依然傻等剩余 25 秒才重连，用户体感极差。
3. **重连后消息断层与重复**：只恢复了 TCP Socket，没有同步断网期间错过的下行消息（漏消息）或没续传断网瞬间卡在发送中的上行消息（假发送失败）。

下面按完整的 **4 阶段重连流水线** 逐一拆解工业级解法。

![移动端弱网重连、指数退避与无感续传流程](./assets-zh/diagram-2.png)

---

## 二、 阶段 1：双通道断线感知与切网防抖

移动端必须同时监听两类断线触发源：
1. **系统网络接口回调（显式切网）**：
   * iOS：`NWPathMonitor` 监听 `pathUpdateHandler`（区分 `satisfied` / `unsatisfied` 及接口类型变化 `wifi ↔ cellular`）。
   * Android：`ConnectivityManager.registerDefaultNetworkCallback` 监听 `onAvailable` / `onLost` / `onCapabilitiesChanged`。
2. **应用层心跳超时（隐式黑洞）**：手机信号满格但运营商 NAT 断链或链路丢包时，系统不会抛出网络事件，依赖客户端发出 `PING` 后 8~10 秒未收到 `PONG` 主动触发 `close()`。

### 关键工程细节：防抖与立即打断退避
* **300ms~500ms 防抖**：地铁切基站或 Wi-Fi 边缘区域，系统可能在 1 秒内连续触发多次网络状态切换。必须合并抖动事件，避免高频反复建连。
* **事件驱动重置退避**：一旦捕获到 `NetworkAvailable`（从无网恢复为有网）或 `AppDidBecomeActive`（切回前台），**立刻取消正在睡眠的退避定时器，将 `attempt` 归零并立即尝试建连**。
* **无网态静默挂起**：若系统明确报告当前无任何可用网络接口（如飞行模式、深井无信号），重连调度器应直接进入 `PAUSED` 态，停止空转重试以节省电量，直到系统回调网络恢复再唤醒。

---

## 三、 阶段 2：截断指数退避 + Full Jitter 防惊群

面对网关重启导致的群体断线，纯固定间隔或纯指数退避（`1s, 2s, 4s, 8s...`）都会导致客户端在相同时间点高度共振。推荐采用 **Truncated Exponential Backoff with Full Jitter**：

$$\text{delay} = \text{random}\Big(\text{minFloor},\ \min(\text{cap},\ \text{base} \times 2^{\text{attempt}})\Big)$$

### 参考实现（Kotlin / 移动端通用状态机）

```kotlin
class BackoffController(
    private val baseMs: Long = 1_000L,
    private val capMs: Long = 30_000L,
    private val minFloorMs: Long = 200L
) {
    private var attempt = 0

    fun nextDelayMs(): Long {
        // 防止移位溢出，限制指数幂上限
        val shift = attempt.coerceAtMost(10)
        val expCap = (baseMs shl shift).coerceAtMost(capMs)
        attempt++
        val span = (expCap - minFloorMs).coerceAtLeast(1L)
        return minFloorMs + kotlin.random.Random.nextLong(span)
    }

    /**
     * 注意：必须在收到服务端 AUTH_OK / RESUME_OK 后才调用 reset()，
     * 切勿在 TCP onOpen 阶段提前 reset，防止鉴权失败陷入高频死循环。
     */
    fun reset() {
        attempt = 0
    }
}
```

> **服务端配合（Graceful Drain）**：网关计划内发布重启时，服务端可在关闭前主动向在线连接分批下发 `GOAWAY(reconnect_jitter_ms=15000)` 控制帧，引导客户端在 15 秒窗口内错峰平滑迁移至新节点，彻底消除发布抖动。

---

## 四、 阶段 3 & 4：会话快恢与双向无感续传

### 1. 会话快恢（Session Resume）
重连后应避免触发全量初始化登录（查全量会话、拉联系人树、同步配置）。客户端本地缓存短期 `session_resume_token`：
* 建连成功后首帧直接发送 `RESUME(token, device_id, local_seq)`；
* 网关校验 Token 有效后，原子更新路由表（并向旧连接发送 kick/close，防止幽灵双活），1 个 RTT 即恢复通信；
* **UI 无感延迟提示**：断线前 3~5 秒 UI 保持静默（不弹“网络已断开”红条），大多数地铁切基站场景会在 2 秒内完成无感恢复。

### 2. 双向无感续传（下行补洞 + 上行 Outbox 重放）
收到 `RESUME_OK(server_max_seq)` 后，客户端立即并发执行两件事：
1. **下行增量拉取（Sync Pull）**：
   * 若 `server_max_seq > local_seq`，按分页（如每页 100 条）拉取 `(local_seq, server_max_seq]` 区间消息；
   * 写入本地 SQLite 时使用 `INSERT OR IGNORE`（以服务端 `server_msg_id` 或 `client_msg_id` 作为唯一约束），按 `seq` 排序展示，同时将实时推送的新消息暂存缓冲，待补洞水位追平后合并，彻底消除乱序与空洞。
2. **上行未决队列续传（Outbox Flush）**：
   * 扫描本地库中状态为 `SENDING`（尚未收到 `SERVER_ACK`）的消息，携带**相同的 `client_msg_id`** 重新发送；
   * 服务端凭 `client_msg_id` 执行幂等校验，已落库则直接回 `SERVER_ACK`，未落库则写入并回 `SERVER_ACK`，用户视角下断网前发出的消息自动丝滑发出。

---

## 五、 系列总复盘

至此，《IM 接入层、扫码登录与弱网实战》4 篇全部完结，覆盖了现代 IM 接入层从建连到自愈的完整闭环：
1. **《Web 扫码登录状态机与未登录控制流隔离》**：五态 Lua 原子流转 + `GETDEL` 一次性票据 + 匿名通道强隔离。
2. **《移动端 IM 心跳策略与半开连接探活实战》**：应用层轻量 `PING/PONG` + 业务顺带保活 + 10s 判死 + `ReadDeadline` 收割 + 前后台自适应。
3. **《Cloudflare / Caddy / HAProxy 真实 IP 透传实战》**：L7 可信代理 CIDR + 从右往左解析，L4 HAProxy `PROXY Protocol v2` + 防火墙双层校验。
4. **《移动端 IM 弱网重连、退避策略与无感续传》**：切网防抖感知 + 指数退避 Full Jitter + Session 快恢 + 按 `local_seq` 双向无感补洞。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
