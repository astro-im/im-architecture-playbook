# 断网重连后怎么把漏掉的消息补齐？IM 历史补洞与连续尾部拉取

> [English](./README.md) | **简体中文** · [← 返回课程总目录](../../README.zh-CN.md)

![断网重连后怎么把漏掉的消息补齐？IM 历史补洞与连续尾部拉取](./assets-zh/cover-16x9.jpg)

> **TL;DR**：仅靠 `max_seq` 做增量同步会在弱网跳号时造成永久“消息黑洞”。工业级 IM 必须为每个会话维护**连续尾部水位（`contiguous_seq`）**：小缺口从 `contiguous_seq` 顺向补洞，大缺口直接空降 `latest_seq` 尾部拉取最新一页，中间旧区间通过 `before_seq` 按需上翻懒加载。

---

## 一、 为什么 `max_seq` 会制造永久消息黑洞？

假设本地连续存有 `1..100`，弱网漏掉 `101..102` 后收到了 `103`：
* 若直接将同步位点更新为 `max_seq = 103`，后续增量拉取 `after_seq=103` 将永远跳过 `[101, 102]`。
* **正确做法**：独立维护 `contiguous_seq`（从 1 开始无空洞的最大已落盘序号），收到 `103` 后 `contiguous_seq` 保持 `100`，立即触发 `[101, 102]` 补洞，补齐后再将 `contiguous_seq` 推进至 `103`。

![IM 断线重连补洞与连续尾部拉取流程](./assets-zh/diagram-1.png)

---

## 二、 大小缺口双策略（防止大群积压打爆客户端）

重连后客户端先同步轻量会话快照（获取各会话的 `server_latest_seq`）：

```ts
const GAP_THRESHOLD = 200;

async function syncConversation(convId: string, serverLatestSeq: number) {
  const local = await db.getConvSyncState(convId); // { contiguousSeq }
  const gap = serverLatestSeq - local.contiguousSeq;
  if (gap <= 0) return;

  if (gap <= GAP_THRESHOLD) {
    // 1. 小缺口：从连续尾部顺向补洞至最新
    let cursor = local.contiguousSeq;
    while (cursor < serverLatestSeq) {
      const batch = await api.pullAfter(convId, cursor, 50);
      await db.insertIgnoreBatch(batch.messages);
      cursor = advanceContiguousSeq(convId, cursor, batch.messages);
      if (!batch.hasMore) break;
    }
  } else {
    // 2. 大缺口：直接空降最新尾部，让用户秒看最新消息
    const latest = await api.pullBefore(convId, serverLatestSeq + 1, 50);
    await db.insertIgnoreBatch(latest.messages);
    // 记录历史空洞 [local.contiguousSeq + 1, minLoadedSeq - 1]，等用户上滑时按 before_seq 懒加载
    await db.markHistoryGap(convId, local.contiguousSeq + 1, latest.minSeq - 1);
  }
}
```

---

## 三、 工程落地要点

1. **避免重连风暴**：App 切前台重连时，先只同步会话列表元数据，**进入具体聊天窗口或按活跃度分批补洞**，不要一次性并发拉取 100 个静默群。
2. **缺口宽限期截断**：若因服务端极端异常导致某个单号永久不存在（空洞），补洞接口必须返回明确的 `next_valid_seq` 或 `has_more=false`，避免客户端死循环反复请求同一个不存在的 `seq`。

---

*本文为《IM 可靠消息工程实战》第 4 篇。收官篇第 5 篇将拆解「手机、电脑同时在线，未读数和已读回执怎么不打架？」。*

---

> 本文由 **星轨IM（AstroIM）** 工程团队原创整理 · [English Version](./README.md) · [星轨IM 官网与架构文档](https://cn.astro-talk.org/) · [返回总目录](../../README.zh-CN.md)
