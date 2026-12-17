# 经过 Cloudflare、Caddy、HAProxy 后，IM 长连接怎么准确拿到客户端真实 IP？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![经过 Cloudflare、Caddy、HAProxy 后，IM 长连接怎么准确拿到客户端真实 IP？](./assets-zh/cover-16x9.jpg)

> 本文是《IM 接入层、扫码登录与弱网实战》系列第 3 篇。系统梳理生产环境多层代理架构（Cloudflare CDN → Caddy/Nginx → HAProxy → IM 网关）下，L7 WebSocket 与 L4 原生 TCP 长连接的客户端真实 IP 透传配置与防伪造安全红线。

![封面图](./assets-zh/diagram-1.png)

## 一、 为什么真实 IP 对 IM 接入层至关重要？

在 IM 系统中，客户端真实 IP 绝不仅仅用来“打一行访问日志”，它直接支撑着接入层的核心风控与运维能力：
1. **边缘限流与抗刷**：针对未登录扫码通道、建连握手、登录接口做单 IP 并发与速率限制。如果网关拿到的是上层代理的内网 IP，限流规则一触发就会误杀全站正常用户。
2. **账号异地登录风控**：扫码确认页、新设备登录提醒需要展示准确的 IP 归属地。
3. **就近接入与弱网排障**：根据客户端真实出口 IP 的运营商（移动/联通/电信）与地域分布，排查特定区域的丢包与断连问题。

当流量经过多层反向代理与负载均衡时，IM 网关的 `Socket.RemoteAddr()` 拿到的只是上一跳代理的地址。下面我们按 **L7 WebSocket** 和 **L4 原生 TCP** 两条链路拆解标准解法。

![多层代理下 IM 长连接真实客户端 IP 透传链路](./assets-zh/diagram-2.png)

---

## 二、 L7 链路：Cloudflare → Caddy → IM WebSocket 网关

WebSocket 建立在 HTTP/1.1 `Upgrade` 握手之上，真实 IP 通过 HTTP Header 逐跳透传。核心原则只有一条：**只在上一跳属于可信代理网段（Trusted Proxies）时，才采信它传来的 IP 头。**

### 1. Cloudflare 边缘层行为
* 开启橙色云（Proxied）后，Cloudflare 边缘节点会向源站请求注入单值的 `CF-Connecting-IP`（覆盖客户端伪造值），并在 `X-Forwarded-For` 尾部追加真实客户端 IP。
* **安全前提**：源站服务器防火墙/安全组必须仅允许 Cloudflare 官方回源 IPv4/IPv6 网段访问 443 端口（或启用 Authenticated Origin Pulls 双向 TLS），防止攻击者绕过 CDN 直连源站伪造 `CF-Connecting-IP`。

### 2. Caddy 反向代理配置（`Caddyfile`）

```caddyfile
{
    servers {
        # 显式声明可信代理网段（Cloudflare 官方 CIDR + 内部 VPC 网段）
        trusted_proxies static \
            173.245.48.0/20 103.21.244.0/22 103.22.200.0/22 \
            104.16.0.0/13 108.162.192.0/18 141.101.64.0/18 \
            162.158.0.0/15 172.64.0.0/13 198.41.128.0/17 \
            10.0.0.0/8
        # 指定提取客户端真实 IP 的 Header 优先级
        client_ip_headers CF-Connecting-IP X-Forwarded-For
    }
}

ws.im-service.example.com {
    reverse_proxy 10.0.2.10:8080 {
        # WebSocket 长连接透传经校验后的真实 IP
        header_up X-Real-IP {http.request.remote.host}
        header_up X-Forwarded-For {http.request.header.X-Forwarded-For}
    }
}
```

### 3. IM 网关侧的防伪造提取逻辑（Go 示例）

在 WebSocket 握手升级（`Upgrade`）阶段，网关必须校验 `r.RemoteAddr` 是否属于内网可信代理 CIDR，严禁直接读取 `X-Forwarded-For` 的最左侧元素：

```go
func extractRealIP(r *http.Request, trustedCIDRs []*net.IPNet) string {
    peerIP := parseHostIP(r.RemoteAddr)
    // 1. 若直连方不在可信代理白名单内，直接返回 peerIP，无视一切伪造 Header
    if !isTrusted(peerIP, trustedCIDRs) {
        return peerIP.String()
    }

    // 2. 优先读取经 Cloudflare/Caddy 清洗过的单值头
    if cfIP := strings.TrimSpace(r.Header.Get("CF-Connecting-IP")); cfIP != "" {
        if ip := net.ParseIP(cfIP); ip != nil {
            return ip.String()
        }
    }

    // 3. 回退到 X-Forwarded-For：务必从右往左剥离可信代理 IP
    if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
        parts := strings.Split(xff, ",")
        for i := len(parts) - 1; i >= 0; i-- {
            candidate := net.ParseIP(strings.TrimSpace(parts[i]))
            if candidate != nil && !isTrusted(candidate, trustedCIDRs) {
                return candidate.String()
            }
        }
    }
    return peerIP.String()
}
```

---

## 三、 L4 链路：HAProxy → IM 原生 TCP 网关（PROXY Protocol v2）

移动端自定义二进制 TCP 长连接没有 HTTP 握手阶段，无法使用 HTTP Header。若前端采用 HAProxy 做四层转发，标准解法是启用 **PROXY Protocol v2**。

### 1. 工作原理
在客户端与 HAProxy、HAProxy 与后端 IM 网关各自完成 TCP 握手后，HAProxy 在转发任何业务字节前，先向后端发送一段定长二进制头（以 12 字节固定签名 `\x0D\x0A\x0D\x0A\x00\x0D\x0A\x51\x55\x49\x54\x0A` 开头），内含真实的源/目 IP 与端口。

### 2. HAProxy 配置

```haproxy
frontend im_tcp_front
    bind *:5222
    mode tcp
    option tcplog
    timeout client 120s
    default_backend im_tcp_back

backend im_tcp_back
    mode tcp
    balance leastconn
    timeout connect 5s
    timeout server 120s
    # 开启 PROXY Protocol v2 二进制透传
    server im-gw-1 10.0.2.11:5222 check send-proxy-v2
    server im-gw-2 10.0.2.12:5222 check send-proxy-v2
```

### 3. IM 网关侧安全解析（Go + `go-proxyproto`）

```go
ln, err := net.Listen("tcp", ":5222")
if err != nil {
    log.Fatal(err)
}

// 强白名单策略：仅允许来自 HAProxy 所在内网子网的连接发送 PROXY 头，其余一律拒绝
policy, err := proxyproto.StrictWhiteListPolicy([]string{"10.0.1.0/24"})
if err != nil {
    log.Fatal(err)
}

proxyLn := &proxyproto.Listener{
    Listener:          ln,
    Policy:            policy,
    ReadHeaderTimeout: 3 * time.Second, // 防止恶意空连接阻塞 Header 读取
}
defer proxyLn.Close()

for {
    conn, err := proxyLn.Accept()
    if err != nil {
        continue
    }
    // 业务层透明获取客户端真实公网 IP
    realAddr := conn.RemoteAddr().String()
    go serveClient(conn, realAddr)
}
```

---

## 四、 生产避坑与安全红线总结

| 风险点 | 常见错误做法 | 正确工程实践 |
| :--- | :--- | :--- |
| **Header 伪造绕过限流** | 直接取 `X-Forwarded-For[0]` | 校验 `peerIP ∈ TrustedCIDRs`，从右往左剥离代理 IP |
| **绕过代理直连源站** | IM 网关端口暴露在公网 | 安全组/防火墙仅放行代理网段，双层校验 |
| **PROXY 头慢速攻击** | 未设置 `ReadHeaderTimeout` | 必须设定 2~3 秒解析超时，防止协程泄漏 |
| **全链路排障困难** | 日志只打解析后的 `real_ip` | 结构化日志同时记录 `real_ip` 与 `peer_ip` |

---

## 五、 总结

多层代理下拿到真实客户端 IP 并不复杂，难的是**在“拿得到”的同时做到“防伪造”**。L7 链路坚持“可信代理 CIDR + 从右往左解析/CF-Connecting-IP”，L4 链路坚持“HAProxy `send-proxy-v2` + 网关白名单 + 读头超时”，再配合源站安全组锁死，就能彻底告别内网 IP 与伪造头隐患。

> **下篇预告（合集收官）**：接入层的最后一道终极考题——手机进地铁、切基站、Wi-Fi 切 5G 瞬间掉线，怎么在避免百万连接重连风暴的同时做到用户无感续传？下一篇拆解《地铁切基站不掉线：移动端 IM 弱网重连、退避策略与无感续传》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
