# Web 扫码登录看着简单，为什么一上线就踩坑？状态机与未登录控制流隔离

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![Web 扫码登录看着简单，为什么一上线就踩坑？状态机与未登录控制流隔离](./assets-zh/cover-16x9.jpg)

> 本文是《IM 接入层、扫码登录与弱网实战》系列第 1 篇。聚焦 Web/桌面端 IM 扫码登录的底层工程设计：五态原子状态机、一次性票据交换，以及高并发场景下未登录控制流与核心 IM 业务网关的隔离架构。

![封面图](./assets-zh/diagram-1.png)

## 一、 为什么“两天写完”的扫码登录，上线后频频翻车？

在 IM 系统的需求评审里，扫码登录往往被低估为一个“前端画个码 + 后端存个 Redis”的常规功能。但真放到生产环境接受高并发、弱网和恶意流量的考验，简陋实现通常会暴露 4 类典型故障：

1. **并发抢码与状态覆盖**：用 `GET` + `SET` 更新二维码状态，两台手机同时扫或确认瞬间撞上过期，导致会话错绑。
2. **票据重放风险**：扫码确认后直接通过轮询接口把长期有效的 `access_token` 明文下发，一旦中间链路或浏览器历史泄漏，凭证直接失守。
3. **钓鱼扫码劫持**：手机端确认弹窗不展示 Web 端 IP 属地与设备信息，用户误扫黑产伪造的二维码导致账号被盗。
4. **未登录连接打爆 IM 网关（最致命）**：为了实现扫码状态的实时推送，直接让未登录页面连入核心 IM WebSocket 网关，导致匿名连接与已登录业务连接混池，不仅容易被空连接耗尽 FD/内存，还极易因某个路由漏检 `isAuthed` 引发越权漏洞。

下面我们从**状态机建模**、**原子化实现**与**控制流隔离架构**三个维度给出可落地的工程方案。

---

## 二、 严谨的五态机设计与 Redis Lua 原子流转

扫码登录的核心是跨端（Web 端 + 移动端 App）的异步状态同步。在服务端必须定义严格的单向五态机：

![Web 扫码登录状态机与未登录控制流隔离](./assets-zh/diagram-2.png)

### 1. 状态定义与迁移约束

| 状态 | 含义 | 允许的下一状态 | 关键不变量（Invariant） |
| :--- | :--- | :--- | :--- |
| `INIT` | 二维码刚生成，等待扫描 | `SCANNED`, `EXPIRED` | `qr_id` 为 128-bit 高熵随机串，初始 TTL = 120s |
| `SCANNED` | 已被某台已登录 App 扫码 | `CONFIRMED`, `CANCELED`, `EXPIRED` | 锁定 `scanned_uid`，不可被其他账号再次覆盖；TTL 补足至少 60s |
| `CONFIRMED` | App 已点击确认 | 终态（仅允许消费一次 Ticket） | 仅 `uid == scanned_uid` 可触发；生成 30s 有效期的 `one_time_ticket` |
| `CANCELED` | App 主动取消 | 终态 | 立即通知 Web 端失效 |
| `EXPIRED` | 超时失效 | 终态 | Redis Key 过期或显式标记 |

### 2. Redis Lua 原子状态迁移脚本

所有状态迁移严禁在应用层拆成 `HGET` + 判断 + `HSET`（存在竞态窗口），必须下沉到 Redis Lua 脚本中原子执行：

```lua
-- scan_qr.lua: INIT -> SCANNED
-- KEYS[1]: qr:session:<qr_id>
-- ARGV[1]: uid
-- ARGV[2]: device_id
-- ARGV[3]: confirm_window_sec (e.g. 60)
local state = redis.call("HGET", KEYS[1], "state")
if not state then
    return {err = "QR_EXPIRED"}
end
if state ~= "INIT" then
    return {err = "QR_ALREADY_USED"}
end

redis.call("HSET", KEYS[1],
    "state", "SCANNED",
    "scanned_uid", ARGV[1],
    "scanned_device", ARGV[2]
)
-- 确保用户扫码后有足够的确认操作窗口
local ttl = redis.call("TTL", KEYS[1])
if ttl < tonumber(ARGV[3]) then
    redis.call("EXPIRE", KEYS[1], tonumber(ARGV[3]))
end
return "OK"
```

确认阶段（`SCANNED -> CONFIRMED`）同样需要校验 `scanned_uid` 一致性，并单独写入一次性票据 Key：

```lua
-- confirm_qr.lua: SCANNED -> CONFIRMED + 签发 one_time_ticket
-- KEYS[1]: qr:session:<qr_id>
-- KEYS[2]: qr:ticket:<ticket_id>
-- ARGV[1]: uid
-- ARGV[2]: ticket_id
-- ARGV[3]: ticket_ttl_sec (30)
local state = redis.call("HGET", KEYS[1], "state")
local scanned_uid = redis.call("HGET", KEYS[1], "scanned_uid")
if not state then
    return {err = "QR_EXPIRED"}
end
if state ~= "SCANNED" then
    return {err = "INVALID_STATE"}
end
if scanned_uid ~= ARGV[1] then
    return {err = "UID_MISMATCH"}
end

redis.call("HSET", KEYS[1], "state", "CONFIRMED", "ticket", ARGV[2])
redis.call("EXPIRE", KEYS[1], tonumber(ARGV[3]))
redis.call("SET", KEYS[2], ARGV[1], "EX", tonumber(ARGV[3]))
return "OK"
```

### 3. 一次性 Ticket 换取正式会话（`GETDEL` 防重放）

Web 端收到 `CONFIRMED` 事件后，拿到的是短命的 `ticket_id`，而不是正式的 `access_token`。随后 Web 端发起一次标准 HTTPS POST 请求 `/auth/qr/exchange`，服务端执行 Redis `GETDEL qr:ticket:<ticket_id>`：
* 存在且未消费：立即删除该 Ticket，签发正式的 `access_token` / `refresh_token`（建议 `HttpOnly + Secure + SameSite=Lax` Cookie）。
* 不存在：直接返回 401，彻底杜绝 Ticket 被二次重放。

---

## 三、 核心架构决策：未登录控制流与 IM 业务长连接强隔离

很多工程师会问：“Web 端反正马上就要连 IM WebSocket 了，为什么不能直接连上 IM 网关，先等扫码状态，确认后再把这条连接标记成已登录？”

在生产级 IM 架构中，**绝对禁止未登录连接进入核心 IM 业务网关**，原因如下：

1. **抗 DDoS 与资源隔离**：IM 业务连接通常绑定了较大的读写 Buffer、业务会话上下文、离线推送订阅句柄等重资源；而扫码页连接属于“匿名、高频、短命”流量。两者混池后，恶意脚本只需批量打开登录页即可打满 IM 网关的 `ulimit -n` 或引发内存 OOM，直接影响已登录用户的消息收发。
2. **最小权限与零越权面**：核心 IM 网关承载了几十个业务指令（单聊、群聊、拉历史、撤回、已读回执等）。只要未登录连接物理上无法触达业务网关，就从根本上消除了“某条 RPC 漏校验鉴权态”的整类安全漏洞。
3. **协议选型更轻量**：扫码状态变更属于**纯服务端单向推送**，根本不需要全双工 WebSocket，使用 **SSE（Server-Sent Events）** 即可完美覆盖，天然走标准 HTTP/2 复用，省去大量握手与心跳维护成本。

### 推荐的隔离实现规范

1. **独立接入端点与限流池**：
   * 扫码状态推送部署在独立的 `auth-edge`（或独立路径 `/api/v1/qr/stream` 路由至独立进程池）。
   * 基于真实客户端 IP（经可信代理白名单校验后提取）限制单 IP 并发流数量（如 ≤ 10）与生成二维码频率（如每分钟 ≤ 20 次）。
2. **硬性生命周期上限**：
   * 每个未登录 SSE/WS 连接在建立时即绑定 125 秒的硬超时 `context.WithTimeout`，到期无论状态如何，服务端主动断开并释放连接。
3. **显式断连切换，拒绝就地升级**：
   * 收到 `CONFIRMED` + `ticket` 后，前端立刻调用 `eventSource.close()` 关闭未登录控制流，通过 HTTPS 换取正式 Token，再用新 Token 与核心 IM 网关建立正式长连接。

---

## 四、 生产环境 Checklist（安全与可用性）

* [ ] **风控展示**：创建二维码时绑定 Web 端真实 IP 归属地与 UA（如 `北京 · Chrome / macOS`），App 扫码确认页强制展示，防范钓鱼二维码。
* [ ] **集群广播解耦**：多实例部署 `auth-edge` 时，App 确认接口落到的节点与 Web 端保持 SSE 连接的节点往往不是同一台。通过 Redis Pub/Sub（按 `qr:notify:<qr_id>` 频道）或轻量内部广播，即可将状态变更精准推给持有该连接的边缘节点。
* [ ] **降级兜底**：部分企业内网防火墙会截断长连接 SSE，前端需支持在 SSE 建连失败时自动降级为带退避的长轮询（Long Polling，单次挂起 15s），保证极端网络下依然能完成扫码登录。

---

## 五、 总结

Web 扫码登录的工程分水岭不在“能不能扫通”，而在于**异常并发下状态是否绝对一致**，以及**匿名流量是否会被隔离在核心 IM 业务边界之外**。做到“五态 Lua 原子流转 + `GETDEL` 一次性票据 + 未登录控制流独立隔离”，这套机制就能稳稳扛住线上真实流量。

> **下篇预告**：连接建立成功只是开始，在移动端地铁、电梯、弱网环境下，为什么不能依赖操作系统自带的 TCP Keepalive？下一篇我们将拆解《别再信 TCP Keepalive 了！移动端 IM 心跳策略与半开连接探活实战》。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
