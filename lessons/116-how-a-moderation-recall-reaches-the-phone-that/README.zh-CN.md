# IM 内容安全与合规应急：敏感词绕过对抗、先发后审与全端强撤回

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![IM 内容安全与合规应急：敏感词绕过对抗、先发后审与全端强撤回](./assets-zh/cover-16x9.jpg)

> **TL;DR**：全量同步调外部审核 API 会把聊天延迟拖垮到 500ms+；纯关键词匹配又极易被插字、繁简、谐音绕过。本文拆解生产级 IM 内容安全架构：**纯内存文本归一化 + AC 自动机同步初筛 (<30ms) → Kafka 异步多模态深审 → 基于递增 `seq` 的全端强撤回指令 (`CMD_FORCE_RECALL`)**，实现在线秒删、离线补删、本地 SQLite 物理抹除。

![封面](./assets-zh/diagram-1.png)

## 1. 敏感词绕过对抗：先归一化，再匹配

灰产常见 5 类绕过手法：零宽/标点插字、全半角混用、繁简异体、同音拼音、BiDi 倒序控制符。送入 AC 自动机前必须在内存中跑一条 `<1ms` 的归一化管线：

```go
func NormalizeForMatch(raw string) string {
	narrowed := width.Narrow.String(raw)
	var b strings.Builder
	b.Grow(len(narrowed))
	for _, r := range narrowed {
		if unicode.IsControl(r) || unicode.IsSpace(r) || unicode.IsPunct(r) || unicode.IsSymbol(r) {
			continue
		}
		if r == 0x200B || r == 0x200C || r == 0x200D || r == 0xFEFF {
			continue
		}
		r = unicode.ToLower(r)
		if s, ok := tradToSimpMap[r]; ok {
			r = s
		}
		b.WriteRune(r)
	}
	return b.String()
}
```

> **双路校验**：归一化纯文本走 AC 自动机 + 高危场景补充无声调拼音串匹配，拦截谐音变体。

![IM 内容安全：先发后审与全端强撤回时序架构](./assets-zh/diagram-2.png)

## 2. 快慢双轨：同步初筛 + 异步“先发后审”

| 轨道 | 目标耗时 | 审核内容 | 处置动作 |
| :--- | :--- | :--- | :--- |
| **同步快轨** | `< 30ms` | 文本归一化 + 红线 AC 自动机；图片 MD5/pHash 黑库 | 命中红线直接拒发；其余立即落库并推送 |
| **异步深审** | `1s ~ 5s` | 上下文拼接文本语义、图片 OCR、鉴黄鉴暴、语音 ASR | 判定违规后触发合规处置中心执行全端强撤回 |

> **动态切轨**：新注册 24h 内账号或高危公海群可配置为**先审后发**，待异步回调 `PASS` 后再扩散。

## 3. 全端强撤回协议（`CMD_FORCE_RECALL`）设计

合规强撤回不能只推一条临时通知（离线设备会漏删），必须作为**带递增 `seq` 的持久化系统指令**写入会话时间线：

```json
{
  "cmd": "CMD_FORCE_RECALL",
  "conv_id": "group_900182",
  "seq": 108492,
  "server_time": 1733551200123,
  "payload": {
    "target_msg_ids": ["msg_7391827391827", "msg_7391827391828"],
    "recall_type": "COMPLIANCE_SYSTEM",
    "placeholder_text": "该消息因违反社区规范已被系统撤回",
    "purge_media_cache": true
  }
}
```

### 服务端与客户端协同闭环

1. **服务端**：物理清空 DB 原文（证据加密转存审计库）+ 删除 OSS 原图并刷 CDN + 写入 `CMD_FORCE_RECALL` 指令并推送。
2. **在线端**：长连接毫秒级接收，立刻覆写本地 SQLite 正文为空、删除本地媒体缓存、刷新会话列表 Last Message 摘要并撤回系统通知栏横幅。
3. **离线端**：下次重连按 `seq` 增量拉取时，自动消费该指令完成本地补删，彻底杜绝残留。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
