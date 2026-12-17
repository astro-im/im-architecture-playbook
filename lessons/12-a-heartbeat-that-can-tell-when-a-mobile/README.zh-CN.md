# 别再信 TCP Keepalive 了！移动端 IM 心跳策略与半开连接探活实战

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![别再信 TCP Keepalive 了！移动端 IM 心跳策略与半开连接探活实战](./assets-zh/cover-16x9.jpg)

> 本文是《IM 接入层、扫码登录与弱网实战》系列第 2 篇。深度拆解移动端长连接中 TCP Keepalive 失效的底层原因、运营商 NAT 老化引发的半开连接问题，以及生产级应用层自适应心跳与僵尸连接收割方案。

![封面图](./assets-zh/diagram-1.png)

## 一、 为什么生产级 IM 从不依赖 TCP Keepalive？

在构建 TCP/WebSocket 长连接网关时，常有开发者直接打开 `SO_KEEPALIVE` 并认为连接保活已经解决。但在真实的移动网络（4G/5G + 复杂 Wi-Fi + 多层反向代理）下，内核级 TCP Keepalive 存在 4 个致命缺陷：

1. **默认探测周期过长**：Linux 默认 `net.ipv4.tcp_keepalive_time = 7200s`、`intvl = 75s`、`probes = 9`，总计超过 2 小时才能触发断开事件，对实时通讯毫无意义。
2. **逐跳（Hop-by-Hop）特性无法穿透代理**：TCP Keepalive 仅在相邻的两个 TCP 端点之间生效。当网关前方存在 HAProxy、Nginx 或云厂商 SLB 时，网关侧的 Keepalive 探测的只是“网关 ↔ 代理”的内网链路，无法感知代理另一侧的真实移动端是否失联。
3. **无法检测应用进程假死**：如果移动 App 进程因死锁、OOM 卡死或进入系统后台冻结态，只要操作系统网络栈仍响应内核 ACK，TCP Keepalive 就会误判连接存活。
4. **运营商 CGNAT 静默回收**：国内运营商移动网络普遍采用 CGNAT，空闲连接通常在 **180~300 秒** 后被静默摘除 NAT 映射表（不发送 `FIN/RST`），且部分 NAT 设备对无载荷的 TCP Keepalive 探针直接丢弃。

结果就是经典的 **半开连接（Half-Open Connection）**：服务端继续往僵尸 Socket 写下行消息，消息全部掉入黑洞，同时接入层 FD 与内存持续泄漏。

---

## 二、 应用层 `PING/PONG` 与双向探活架构

要同时穿透运营商 NAT 并验证对端业务进程存活，必须在应用层实现轻量级 `PING/PONG` 协议，并在客户端与服务端建立对称的超时收割机制：

![移动端 IM 自适应心跳与半开连接探活架构](./assets-zh/diagram-2.png)

### 1. 二进制轻量帧设计
心跳属于高频控制流，应避免 JSON 文本序列化开销。推荐自定义 4~8 字节定长二进制帧：

```text
+-----------+-----------+-------------------+
| Magic(1B) | OpCode(1B)|    PingSeq(2B)    |
+-----------+-----------+-------------------+
  0xA5        0x01(PING)   uint16 big-endian
  0xA5        0x02(PONG)   echo PingSeq
```

通过 `PingSeq` 匹配对应 `PONG`，客户端还能顺带计算实时 **RTT（Round-Trip Time）**，作为后续弱网探测与切网判断的输入指标。

### 2. 空闲计时与业务顺带保活（Piggyback）
心跳定时器的触发条件应为 **“链路静默时长 ≥ T”**，而不是固定周期轮询。每当客户端成功发送业务帧或收到服务端任意下行帧时，立即重置空闲计时器，最大程度减少无效信令与射频唤醒。

### 3. 客户端半开快速判死（Fail-Fast）
客户端发出 `PING` 后启动 `pongTimeout = 8~10s` 计时器：
* 超时未收到匹配 `PONG`：立刻判定当前链路为半开黑洞，**主动关闭 Socket**，触发重连状态机（而非等待操作系统长达数分钟的 TCP 重传超时）。

### 4. 服务端 `SetReadDeadline` 零开销收割僵尸连接
在 Go / Netty 等高并发接入网关中，应遵循 **“客户端主动发 PING，服务端被动回 PONG + 读超时收割”** 的模式，避免百万连接下服务端维护海量下行定时器。

```go
const (
	// 服务端读超时应略大于客户端最大后台心跳间隔，或根据前后台状态动态下发
	fgReadTimeout = 90 * time.Second
	bgReadTimeout = 300 * time.Second
)

func (c *Conn) serveRead() {
	defer func() {
		_ = c.rawConn.Close()
		// 关键：原子摘除在线路由，确保后续消息立刻切入离线推送（APNs/厂商通道）
		c.router.Unbind(c.uid, c.deviceID, c.connID)
	}()

	for {
		timeout := fgReadTimeout
		if c.isBackground.Load() {
			timeout = bgReadTimeout
		}
		_ = c.rawConn.SetReadDeadline(time.Now().Add(timeout))

		frame, err := c.readFrame()
		if err != nil {
			// 包含 ReadTimeout、EOF、RST 等全部异常，直接退出并清理资源
			return
		}

		switch frame.OpCode {
		case OpPing:
			_ = c.writeFrame(Frame{OpCode: OpPong, Seq: frame.Seq})
			c.router.RefreshTTL(c.uid, c.deviceID, timeout+30*time.Second)
		case OpAppState:
			// 客户端切前后台时主动上报，动态调整服务端 ReadDeadline
			c.isBackground.Store(frame.Payload[0] == 1)
		default:
			c.handleBusiness(frame)
		}
	}
}
```

> **工程细节**：注意在 `Unbind` 摘除在线路由时，务必带上 `connID` 做 CAS 校验（仅当路由表中当前绑定的是该 `connID` 时才删除），防止“旧连接超时延迟清理，误把刚重连上来的新连接路由给删了”的经典线上 Bug。

---

## 三、 兼顾保活与省电：自适应心跳策略

移动设备的蜂窝基带（4G/5G Modem）从休眠态（`RRC_IDLE`）被唤醒至连接态（`RRC_CONNECTED`）并回落需要消耗可观电量。心跳间隔过短（如 10s）会导致基带永远无法休眠，电量雪崩；过长（如 6 分钟）又会被运营商 NAT 掐断。

生产环境推荐采用 **状态分级 + 动态探测** 策略：

| 运行状态 | 推荐心跳间隔 | 服务端 `ReadDeadline` | 说明 |
| :--- | :--- | :--- | :--- |
| **前台活跃** | `25s ~ 30s` | `90s` | 保证弱网/进电梯时秒级感知断线并快速重连 |
| **后台驻留（Android）** | `120s ~ 240s` | `300s` | 卡在运营商 NAT 3~5 分钟老化红线内，配合系统对齐唤醒省电 |
| **后台挂起（iOS）** | 主动断开或顺从系统挂起 | 快速清理路由 | iOS 严格限制后台 Socket 存活，切后台后将通知无缝交由 APNs |
| **动态探测（进阶）** | `60s -> 120s -> 180s -> 240s` | 动态同步 | 连续成功则递增试探，遇到 NAT 断连则回退至上一稳定步长 |

---

## 四、 总结

移动端 IM 心跳不是“定时发个包”这么简单，它本质上是**在运营商 NAT 老化红线、半开连接探测灵敏度、以及手机基带续航三者之间寻找最优平衡点**。用应用层极简二进制 `PING/PONG` 替代 TCP Keepalive，配合业务顺带保活、客户端 10s 快速判死与服务端带 `connID` CAS 的 `ReadDeadline` 收割，即可彻底根治僵尸连接与消息黑洞。

> **下篇预告**：当 IM 网关前面串了 Cloudflare、Caddy 和 HAProxy 多层代理后，服务端拿到的对端 IP 全变成了内网代理地址。下一篇拆解《经过 Cloudflare、Caddy、HAProxy 后，IM 长连接怎么准确拿到客户端真实 IP？》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
