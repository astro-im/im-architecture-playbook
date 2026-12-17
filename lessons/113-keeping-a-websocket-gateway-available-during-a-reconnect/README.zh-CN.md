# WebSocket 长连接防打爆：应对 CC 攻击与慢速连接耗尽的分级防护

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![WebSocket 长连接防打爆：应对 CC 攻击与慢速连接耗尽的分级防护](./assets-zh/cover-16x9.jpg)

> **TL;DR**：WebSocket 是有状态长连接，极易被低带宽的握手 CC 攻击和 Slowloris 慢速半开连接打爆 FD 与内存。本文给出一套可直接落地的四级防御方案：**HAProxy L4 边缘限连 → Nginx L7 握手限流 → Go 网关五把硬锁（全局水位/3s首包鉴权/64KB帧上限/读超时/令牌桶）→ Linux 内核防溢出调优**。

![封面](./assets-zh/diagram-1.png)

## 1. 攻击面分析：为什么低带宽也能打挂 IM 网关？

与无状态 HTTP 短连接不同，WebSocket 连接建立后长期占用内核 Socket FD、Go 读写协程、TLS 上下文与收发缓冲区。线上最常见的三类应用层攻击：

| 攻击类型 | 攻击手法 | 直接后果 |
| :--- | :--- | :--- |
| **WS 握手 CC 风暴** | 高频发起 `TLS + HTTP Upgrade` 并附带随机 Token，建连即断 | CPU 在非对称加密与鉴权 Redis 上打满，正常用户超时 |
| **Slowloris 慢速耗尽** | 极慢发送 HTTP Header，或 Upgrade 后永不发 Auth 帧占着茅坑 | FD 耗尽（`too many open files`）、堆内存与协程泄漏 |
| **超大帧 / 分片炸弹** | 持续发送 `FIN=0` 的 Continuation Frame 撑爆读缓冲 | 网关进程 OOM Kill，引发全员断线重连雪崩 |

![WebSocket 长连接四级防打爆架构](./assets-zh/diagram-2.png)

## 2. 第一级防线：HAProxy（L4 边缘层）扼杀慢速握手与单 IP 并发

利用 `stick-table` 统计源 IP 并发连接数和 10 秒建连速率，并收紧 `timeout http-request` 直接阻断 Slowloris：

```haproxy
frontend ws_edge_in
    bind *:443 ssl crt /etc/haproxy/certs/im.pem alpn http/1.1
    mode http

    timeout http-request 5s
    timeout client 65s
    timeout tunnel 120s

    stick-table type ipv6 size 1m expire 60s store conn_cur,conn_rate(10s)
    tcp-request connection track-sc0 src

    acl is_whitelist src -f /etc/haproxy/whitelist.lst
    tcp-request connection reject if !is_whitelist { sc0_conn_cur gt 30 }
    tcp-request connection reject if !is_whitelist { sc0_conn_rate gt 20 }

    default_backend im_ws_gateway
```

> **工程建议**：企业 Wi-Fi / 校园网存在 NAT 共享公网 IP，建议维护常态阈值（如 150）与战时阈值（如 30）两套策略，告警触发时动态切换，避免平时误伤。

## 3. 第二级防线：Nginx（L7 网关层）握手限流与超时收口

WebSocket 升级前是一次标准 HTTP 请求，直接复用 `limit_conn` + `limit_req` 保护后端：

```nginx
http {
    limit_conn_zone $binary_remote_addr zone=ws_conn_per_ip:50m;
    limit_req_zone  $binary_remote_addr zone=ws_handshake_rate:50m rate=5r/s;

    server {
        listen 443 ssl;
        server_name ws.example-im.com;

        client_header_timeout 5s;
        client_body_timeout   5s;
        send_timeout          10s;
        keepalive_timeout     15s;

        location /ws {
            limit_conn ws_conn_per_ip 30;
            limit_conn_status 429;

            limit_req zone=ws_handshake_rate burst=10 nodelay;
            limit_req_status 429;

            proxy_pass http://im_ws_backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header X-Real-IP $remote_addr;

            proxy_connect_timeout 3s;
            # 心跳周期 30s -> 读超时设 75s，禁止配 86400s 养僵尸连接
            proxy_read_timeout 75s;
            proxy_send_timeout 15s;
        }
    }
}
```

## 4. 第三级防线：Go WebSocket 网关的五把硬锁

面对分布式肉鸡池（分散代理 IP），单 IP 限流会失效，必须在 Go 网关进程内实施 5 项硬性约束：

1. **全局连接水位熔断**（保老用户在线不雪崩）
2. **首包鉴权 3s 强超时**（未鉴权连接绝不滞留）
3. **单帧大小上限 64KB**（防超大帧/分片 OOM）
4. **每次读循环刷新 `SetReadDeadline`**（自动收割死连接）
5. **单连接令牌桶限流**（防合法连接高频刷垃圾帧）

```go
package gateway

import (
	"net/http"
	"sync/atomic"
	"time"

	"github.com/gorilla/websocket"
	"golang.org/x/time/rate"
)

const (
	MaxGlobalConns    int64 = 100_000
	AuthReadTimeout         = 3 * time.Second
	HeartbeatTimeout        = 75 * time.Second
	MaxMessageBytes   int64 = 64 * 1024
)

var activeConns atomic.Int64

func HandleWS(w http.ResponseWriter, r *http.Request) {
	if activeConns.Load() >= MaxGlobalConns {
		http.Error(w, "gateway busy", http.StatusServiceUnavailable)
		return
	}

	conn, err := upgrader.Upgrade(w, r, nil)
	if err != nil {
		return
	}
	activeConns.Add(1)
	defer func() {
		conn.Close()
		activeConns.Add(-1)
	}()

	conn.SetReadLimit(MaxMessageBytes)

	// 首包鉴权强超时
	_ = conn.SetReadDeadline(time.Now().Add(AuthReadTimeout))
	_, firstMsg, err := conn.ReadMessage()
	if err != nil {
		return
	}
	uid, err := verifyAuthPacket(firstMsg)
	if err != nil {
		_ = conn.WriteControl(
			websocket.CloseMessage,
			websocket.FormatCloseMessage(websocket.ClosePolicyViolation, "auth failed"),
			time.Now().Add(time.Second),
		)
		return
	}

	// 单连接令牌桶 + 心跳读超时
	limiter := rate.NewLimiter(rate.Limit(10), 20)
	for {
		_ = conn.SetReadDeadline(time.Now().Add(HeartbeatTimeout))
		msgType, payload, err := conn.ReadMessage()
		if err != nil {
			break
		}
		if !limiter.Allow() {
			return
		}
		dispatchMessage(uid, msgType, payload)
	}
}
```

> **性能优化提示**：高负载 IM 网关建议在首包鉴权通过后再分配写协程与业务上下文；若需单机扛 50 万+ 连接，可替换为基于 `epoll` 的 `gobwas/ws` + `gnet` 模型，将单连接内存开销压低至 4KB 左右。

## 5. 第四级防线：Linux 内核参数生产基线

在 `/etc/sysctl.conf` 中加固半连接队列与 FD 回收策略：

```ini
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 65535
net.core.somaxconn = 65535
net.ipv4.tcp_synack_retries = 2
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_max_tw_buckets = 200000
fs.file-max = 2097152
```

## 6. 故障应急排查速查命令

- 查看 TCP 状态分布（定位 SYN Flood 还是僵尸连接）：
  ```bash
  ss -tan | awk '{print $1}' | sort | uniq -c
  ```
- 提取当前连接数 Top 20 源 IP：
  ```bash
  ss -tn state established | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head -n 20
  ```
- **终极兜底开关**：遭遇海量分散肉鸡 CC 时，开启“新连接强制 Ticket 准入”，要求客户端先通过人机校验换取 15 秒一次性 `ws_ticket`，未携带合法 Ticket 的 Upgrade 请求在边缘层直接返回 403，毫秒级止血。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
