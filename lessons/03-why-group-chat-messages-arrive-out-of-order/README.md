# Why Group Chat Messages Arrive Out of Order: Per-Conversation Monotonic `seq` and the Multi-Device Clock Trap

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why Group Chat Messages Arrive Out of Order: Per-Conversation Monotonic `seq` and the Multi-Device Clock Trap](./assets/cover-16x9.jpg)

> **TL;DR**: Client local clocks, cluster server timestamps, and even Snowflake IDs cannot guarantee strict message ordering or gap detection in an instant messaging system. Production IM architectures assign a **contiguous, strictly monotonic logical sequence number (`seq`) scoped to each conversation (`conv_id`)**. The server allocates `seq` serially per conversation, clients always sort exclusively by `seq`, and timestamps are reserved strictly for UI display.

![Clock Skew vs Per-Conversation Monotonic seq](./assets/diagram-1.png)

---

## 1. Why Timestamps and Snowflake IDs Fail in IM Ordering

When teams build their first chat system, they almost always sort messages by `created_at` or a globally unique ID. Both break down under real-world traffic:

1. **Client Clock Skew**: Users have devices with drifting clocks, different timezones, or manually altered system time. Sorting by client-generated timestamps makes messages "time-travel" above earlier replies.
2. **Server Multi-Node Clock Drift**: Even with NTP enabled across your backend cluster, nodes still experience tens of milliseconds of skew and occasional backward clock jumps. Two messages sent within the same 50ms window can easily invert across different API servers.
3. **The Hidden Flaw of Snowflake IDs**: Snowflake IDs are roughly time-ordered, which makes them look tempting—until you need **gap detection**. Within a single conversation, Snowflake IDs are **non-contiguous** (e.g., `100081` jumps to `100459`). When a mobile client reconnects after a subway tunnel, it has **no way to tell whether messages were dropped in between**, making precise hole-filling impossible.

---

## 2. Why Per-Conversation Contiguous Monotonic `seq` Is Mandatory

Instead of relying on wall-clock time or global IDs, every conversation (`conv_id`) owns its own independent, strictly contiguous sequence counter (`1, 2, 3, ...`):

* **Zero Cross-Conversation Contention**: Because `seq` is partitioned by `conv_id`, Group A and Group B never contend on the same lock, allowing seamless horizontal scaling.
* **Single Source of Truth Across All Members**: Every participant in a group chat receives the exact same `seq` for a given message—eliminating ordering discrepancies between iOS, Android, and Web clients.
* **Built-In Gap Detection**: If a client's local max `seq` is `101` and a push arrives with `seq = 104`, it instantly knows range `[102, 103]` is missing and can pull those exact messages on demand.

---

## 3. Three Production Architectures for Server-Side `seq` Allocation

Depending on your scale and deployment model, there are three battle-tested ways to allocate contiguous `seq` numbers:

1. **Redis `INCR` + DB `MAX(seq)` Cold-Start Recovery**: Lightweight and fast. Always wrap cold-start initialization in a Lua script so an evicted or expired Redis key never resets `seq` back to `1`.
2. **Consistent-Hash Routing to a Single-Threaded Actor (Pekko / Akka / Go Channel)**: Hash-route all writes for a given `conv_id` to a dedicated single-threaded actor that allocates `seq` and persists sequentially. This eliminates concurrent out-of-order commits and sequence gaps—making it the gold standard for high-concurrency IM backends.
3. **Database Row Lock / Sequence Table**: Ideal for smaller private/on-premise deployments that prioritize operational simplicity with zero extra middleware dependencies.

---

## 4. Client-Side Sorting and Optimistic Rendering

On the client (SQLite / IndexedDB), **never** sort the chat timeline by `created_at`. Always sort by `seq` while keeping unsent optimistic messages anchored cleanly at the bottom:

```sql
-- Always query the chat timeline by seq ASC, never by created_at
SELECT * FROM messages
WHERE conv_id = ?
ORDER BY
  CASE WHEN seq > 0 THEN seq ELSE 9223372036854775807 END ASC,
  local_created_at ASC
LIMIT 50;
```

* Messages still in the `SENDING` state (before `SERVER_ACK` arrives) hold `seq = 0` and render optimistically at the bottom of the viewport.
* Once `SERVER_ACK` returns the official `seq`, the client updates the row in place and the message settles smoothly into its canonical position without jarring UI jumps.

---

*This is Part 3 of the **Production IM Reliability Engineering** series by [AstroIM](https://astro-talk.org/). Next up: how to repair missing message ranges after reconnect using history gap-filling and continuous tail sync.*

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/why-group-chat-messages-arrive-out-of-order-per-conversation-monotonic-seq-and-the-multi-device-30m2) · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
