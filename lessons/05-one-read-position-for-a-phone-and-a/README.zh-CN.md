# 手机、电脑同时在线，未读数和已读回执怎么不打架？

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![手机、电脑同时在线，未读数和已读回执怎么不打架？](./assets-zh/cover-16x9.jpg)

> **TL;DR**：多端并发下维护 `unread_count` 加减法必然出现负数和不一致。工业级 IM 统一用**单调递增的已读水位线 `read_seq`** 替代计数：`unread_count = max(0, latest_seq - read_seq)`，服务端用 `GREATEST(read_seq, ?)` 防乱序回退，并向同账号其他在线端广播 `READ_SYNC` 实现红点秒消。

---

## 一、 为什么 `unread_count` 加减法在多端下必崩？

* 弱网重传或双端并发清零导致重复扣减（甚至出现负数）；
* 新设备首次登录无法准确还原历史已读状态；
* 撤回/删除消息时，维护计数器边界条件极多。

![多端已读水位（Read Watermark）同步](./assets-zh/diagram-1.png)

---

## 二、 核心模型：单调递增已读水位 `read_seq`

### 1. 服务端原子更新（严防旧包倒退水位）
```sql
INSERT INTO user_conv_read_state (user_id, conv_id, read_seq, updated_at)
VALUES ($1, $2, $3, NOW())
ON CONFLICT (user_id, conv_id)
DO UPDATE SET
  read_seq   = GREATEST(user_conv_read_state.read_seq, EXCLUDED.read_seq),
  updated_at = NOW()
RETURNING read_seq;
```

### 2. 多端同步广播与客户端节流
* 客户端上报前做 **500ms~1s 节流合并（Debounce）**，只上报视口内最大 `seq`；
* 服务端水位推进后，仅向该用户的其他在线 `device_id` 推送轻量 `READ_SYNC(conv_id, read_seq)`；
* 单聊已读回执直接同步对端 `peer_read_seq`：所有 `seq <= peer_read_seq` 的我方消息自动渲染为已读，零按条存储开销。

---

*本文为《IM 可靠消息工程实战》第 5 篇（收官篇）。欢迎在评论区留言交流你们的多端同步或群聊已读回执实现方案。*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
