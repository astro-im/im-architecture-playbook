# Why Retries Create Duplicate Chat Messages (And How to Build End-to-End IM Idempotency)

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why Retries Create Duplicate Chat Messages (And How to Build End-to-End IM Idempotency)](./assets-en/cover-16x9.jpg)

> **TL;DR:** The moment you add timeout retries (at-least-once delivery) to an instant messaging system, duplicate messages become mathematically inevitable. Eliminating duplicates requires **two independent lines of defense**: on the **uplink**, reuse an immutable `client_msg_id` paired with a **Redis dedup window + DB composite unique index** (always returning the original `SERVER_ACK`, never `409 Conflict`); on the **downlink**, enforce a local SQLite unique constraint with **`INSERT OR IGNORE`** so duplicate pushes never inflate unread counts or spawn twin chat bubbles.

---

## 1. Why Duplicate Messages Always Happen in Production IM

In [Part 1](https://dev.to/astroim/why-your-im-app-still-loses-messages-over-tcp-and-how-to-build-a-3-stage-ack-loop-b6l), we solved message loss with a 3-stage application-level ACK loop and bounded exponential retries. That immediately introduces the classic distributed systems tradeoff: **at-least-once delivery creates duplicates.**

In real-world chat apps, duplicates come from two paths:

1. **Uplink retry collision:** The server durably commits the message to the database, but `SERVER_ACK` gets dropped on a flaky mobile link. The sender's retry timer fires and transmits the exact same message again.
2. **Downlink push-pull collision:** The receiver saves the message to local SQLite, but `CLIENT_ACK` drops so the server pushes again—or right as the client reconnects, a live `PUSH` frame and an incremental `PULL` sync return the exact same `seq` simultaneously.

![End-to-End IM Idempotency Dual Defense](./assets-en/diagram-1.png)

---

## 2. Server-Side Uplink Idempotency: Redis Hot Cache + DB Unique Index

The non-negotiable client invariant: generate a globally unique `client_msg_id` (UUIDv7 or Snowflake) **before the first send attempt**, and **reuse that exact same `client_msg_id` across every automatic retry AND every manual tap on the red retry icon.**

### Layer 1: Redis Dedup Window (Catches 99.9% of Retries)

Cache the original `ServerAck` in Redis for 24 hours keyed by `(conv_id, sender_id, client_msg_id)`:

```text
Key:   im:dedup:{conv_id}:{sender_id}:{client_msg_id}
Value: {"server_msg_id": "m_90812", "seq": 105, "server_time": 1733500123000}
TTL:   24h
```

```go
func HandleSendMsg(ctx context.Context, req *SendMsgReq) (*ServerAck, error) {
    dedupKey := fmt.Sprintf("im:dedup:%s:%s:%s", req.ConvID, req.SenderID, req.ClientMsgID)

    // 1. Hot-path check: Redis idempotency window
    if cached, err := redis.Get(ctx, dedupKey); err == nil && cached != nil {
        // Duplicate retry: do NOT insert again, do NOT re-push—return original ACK!
        return cached, nil
    }

    // 2. Allocate monotonic seq & persist synchronously (protected by DB unique index)
    ack, err := db.InsertMessageWithUniqueKey(ctx, req)
    if errors.Is(err, ErrDuplicateKey) {
        // Cold-path fallback (Redis eviction / TTL expiry): query original record & return original ACK
        return db.QueryAckByClientMsgID(ctx, req.ConvID, req.SenderID, req.ClientMsgID)
    }
    if err != nil {
        return nil, err
    }

    // 3. Populate Redis dedup window and fan out asynchronously to receivers
    _ = redis.Set(ctx, dedupKey, ack, 24*time.Hour)
    asyncPushToReceivers(ack, req)
    return ack, nil
}
```

### Layer 2: Database Composite Unique Index (Cold-Path Safety Net)

Redis is a cache, not your source of truth. Always back it with a hard database constraint:

```sql
ALTER TABLE im_messages
  ADD CONSTRAINT uk_conv_sender_client_msg
  UNIQUE (conv_id, sender_id, client_msg_id);
```

> **Critical API rule:** When a duplicate `client_msg_id` arrives, **always return the original `ServerAck` with HTTP/RPC success.** Never return `409 Conflict` or an error code—otherwise the client marks a successfully delivered message as `FAILED` and tricks the user into retrying forever.

---

## 3. Receiver-Side Downlink Idempotency: Local SQLite `INSERT OR IGNORE`

Even with a spotless server, downlink duplicates still happen whenever `CLIENT_ACK` drops or `PUSH` and `PULL` race after reconnect.

Protect the receiver with a unique constraint on `server_msg_id` (and `(conv_id, seq)`) in local SQLite, and make every incoming write go through `INSERT OR IGNORE`:

```sql
INSERT OR IGNORE INTO messages (server_msg_id, client_msg_id, conv_id, seq, payload)
VALUES (?, ?, ?, ?, ?);
```

Then branch strictly on affected rows:

- **`changes() == 1` (New message):** Increment the conversation unread counter and emit a UI update event.
- **`changes() == 0` (Duplicate):** Do **not** bump the unread badge and do **not** render a second bubble—**but still return `CLIENT_ACK`** so the server stops retrying the push.

---

## Up Next in This Series

Now that messages are guaranteed **never lost** (Part 1) and **never duplicated** (Part 2), what happens when two users reply in the same group chat and their devices disagree on the order?

In **Part 3**, we'll dissect **why client timestamps break chat ordering—and how per-conversation monotonic `seq` fixes it.**

---

*Written by the AstroIM engineering team (https://astro-talk.org/).*

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/why-retries-create-duplicate-chat-messages-and-how-to-build-end-to-end-im-idempotency-21l4) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
