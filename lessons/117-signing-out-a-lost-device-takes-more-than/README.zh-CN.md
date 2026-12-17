# 账号被盗、Token 泄露怎么紧急止损？IM 会话吊销与全端实时踢人架构

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![账号被盗、Token 泄露怎么紧急止损？IM 会话吊销与全端实时踢人架构](./assets-zh/cover-16x9.jpg)

> **TL;DR**：纯无状态 JWT 无法主动吊销，WebSocket 长连接在建连后也不会重复验签，导致“用户改完密码，盗号者照常聊天”。本文给出一套毫秒级止损架构：**`token_version` 版本号递增作废旧 JWT + 短 TTL 黑名单支持单端踢出 + Redis Pub/Sub 全集群广播强断 TCP + 解绑离线 Push Token**。

![封面](./assets-zh/diagram-1.png)

## 1. IM 账号被盗的两大止损盲区

1. **短连接盲区**：长有效期无状态 JWT（如 7 天）在改密或封号后依然可通过签名校验。
2. **长连接盲区**：WebSocket 仅在握手时校验过 Token，只要 TCP 不断，盗号端可继续实时收发消息。

![账号被盗紧急止损：Token 吊销与全端实时踢人架构](./assets-zh/diagram-2.png)

## 2. 短连接止损：`token_version` + 双 Token 吊销机制

- **Access Token (JWT)**：压缩至 15~30 分钟，Payload 携带 `uid`、`device_id`、`jti`、`ver`。
- **Refresh Token**：持久化存储在 Redis/DB，按 `(uid, device_id)` 管理。
- **全局吊销（改密/封禁）**：原子递增 `auth:ver:{uid}`（如 `v3 -> v4`）并清空所有 Refresh Token。API 网关校验 `jwt.ver < current_ver` 直接返回 `401`，无需维护海量 JWT 黑名单。
- **单设备精准踢出**：不改全局版本号，删除目标设备 Refresh Token，并将 `device_id` 写入短 TTL 黑名单（`TTL = Access Token 最大有效期`，如 30 分钟）。

## 3. 长连接止损：全集群广播 + 物理 Close TCP

Auth Service 完成吊销后，通过 Redis Pub/Sub（或 MQ 广播模式）向所有 WS Gateway 推送 `SESSION_KICK_OUT` 事件：

```json
{
  "event": "SESSION_KICK_OUT",
  "uid": "u_1008699",
  "min_valid_version": 4,
  "target_device_ids": [],
  "exclude_device_id": "dev_ios_a92f",
  "reason_code": "PASSWORD_CHANGED",
  "ts": 1733552000123
}
```

WS 网关收到广播后的核心处理逻辑（Go）：

```go
func (gw *WSGateway) OnKickOutEvent(evt *KickOutEvent) {
	for _, c := range gw.connManager.GetUserConns(evt.UID) {
		if evt.ExcludeDeviceID != "" && c.DeviceID == evt.ExcludeDeviceID {
			continue
		}
		if evt.MinValidVersion > 0 && c.TokenVersion >= evt.MinValidVersion {
			continue
		}
		if len(evt.TargetDeviceIDs) > 0 && !slices.Contains(evt.TargetDeviceIDs, c.DeviceID) {
			continue
		}
		// 1. 限时 500ms 下发踢人提示帧
		_ = c.WriteWithTimeout(buildKickPacket(evt), 500*time.Millisecond)
		// 2. 不等客户端响应，强制物理 Close TCP 连接
		gw.connManager.RemoveAndClose(c)
	}
}
```

## 4. 生产必做的三道兜底

1. **心跳周期巡检**：每 60 秒批量 Pipeline 核对在线连接的 `token_version`，防止某节点因网络抖动漏收 Pub/Sub 广播。
2. **解绑离线推送 Token（APNs/FCM）**：踢掉设备的同时必须删除该设备的 Push Token，避免盗号端虽断连却仍能在系统锁屏通知栏偷看消息预览。
3. **客户端清理本地凭证**：收到 `CMD_KICK_OUT` 后立即销毁内存密钥、本地 Token，阻止自动重连死循环。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
