# 群聊被“炸群”刷屏怎么办？IM 消息洪峰限流、畸形包拦截与影子封禁

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![群聊被“炸群”刷屏怎么办？IM 消息洪峰限流、畸形包拦截与影子封禁](./assets-zh/cover-16x9.jpg)

> **TL;DR**：大群炸群不仅通过 Fanout 写扩散打爆服务端推送网关，还会用 Zalgo 叠加字符、超深嵌套 JSON 卡死群成员手机。本文给出三层防御架构：**协议层畸形包清洗 → 单人/群水位/重复内容三级限流 → Shadowban 隔离路由（回伪造成功 ACK，断绝全员扩散）**。

![封面](./assets-zh/diagram-1.png)

## 1. 炸群攻击的双重破坏面

- **服务端写扩散放大**：5000 人大群每秒涌入 50 条炸群消息 = **25 万条/秒**下行推送洪峰，瞬间拖垮推送集群和队列。
- **客户端渲染炸弹**：利用大量连续 Unicode 组合附加符（Zalgo Text）、BiDi 控制符（`U+202E`）或超深嵌套 JSON 富文本卡片，让移动端主线程直接卡死或 OOM 闪退。

![群聊防炸群限流与影子封禁流转架构](./assets-zh/diagram-2.png)

## 2. 第一层：网关协议校验与畸形载荷清洗

在消息落库前执行 4 项硬性规则：
1. UTF-8 字节上限 4KB，换行符 `<= 50`（防空行刷屏）。
2. 限制连续 Unicode 组合符（`Mn`/`Me`）最多 2 个，剔除 BiDi 方向覆盖符与零宽干扰符。
3. 富文本/卡片 JSON 最大嵌套深度 `<= 6`，Key 总数 `<= 50`。
4. `@all` 必须由服务端强校验管理员权限，单条消息 `@` 上限 10 人。

```go
func SanitizeGroupText(raw string) (string, error) {
	if len(raw) == 0 || len(raw) > 4096 || !utf8.ValidString(raw) {
		return "", errors.New("invalid payload")
	}
	var b strings.Builder
	b.Grow(len(raw))
	newlines, marks := 0, 0
	for _, r := range raw {
		if (r >= 0x202A && r <= 0x202E) || (r >= 0x2066 && r <= 0x2069) || r == 0x200B || r == 0xFEFF {
			continue
		}
		if r == '\n' {
			newlines++
			if newlines > 50 {
				continue
			}
		}
		if unicode.Is(unicode.Mn, r) || unicode.Is(unicode.Me, r) {
			marks++
			if marks > 2 {
				continue
			}
		} else {
			marks = 0
		}
		b.WriteRune(r)
	}
	return b.String(), nil
}
```

## 3. 第二层：群聊三级限流模型

| 层级 | 维度 | 触发动作 |
| :--- | :--- | :--- |
| **L1 单人单群** | 10s / 5 条，60s / 15 条 | 超限警告，连续触发转入 Shadowban |
| **L2 群全局水位** | 单群总吞吐 > 20 条/秒 | 自动切入 `SLOW_MODE`（非管理员 10s 发言冷却），防多号协同炸群 |
| **L3 重复内容检测** | 正文归一化 Hash / SimHash 30s 出现 >= 5 次 | 跨账号识别复制粘贴刷屏，批量打标 Shadowban |

## 4. 第三层：Shadowban（影子封禁）隔离路由

直接返回 `403 已封禁` 会触发黑产脚本在秒级自动切换下一个僵尸号。采用 **Shadowban 隔离路由** 可让攻击者空转消耗自身资源：

- **对发送者**：立刻返回伪造的 `200 OK` 成功 ACK，发送者本地 UI 正常显示“已发送”。
- **对群与其他成员**：**不写入群时间线、不递增群 `seq`、不触发 Fanout 推送与离线推送**，其他成员完全零感知。
- **审计留证**：原始消息异步落独立审计表 `audit_shadowban_msgs`。

```go
if s.riskClient.IsShadowbanned(ctx, req.GroupID, req.SenderID) {
	s.auditQueue.PublishAsync(req.GroupID, req.SenderID, cleanText)
	return &SendAck{
		ClientMsgID: req.ClientMsgID,
		ServerMsgID: snowflake.GeneratePseudoID(),
		ServerTime:  time.Now().UnixMilli(),
		Status:      StatusOK,
	}, nil
}
```

## 5. 客户端防卡死协同兜底

1. 单条超长消息默认折叠截断（仅渲染前 500 字），排版计算下沉子线程。
2. 高频群消息采用 **150ms~200ms 窗口批量合并刷新 UI**，避免逐条重绘导致主线程掉帧。

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
