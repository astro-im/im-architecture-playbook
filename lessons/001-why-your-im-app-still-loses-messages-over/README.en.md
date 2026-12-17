# Why Your IM App Still Loses Messages Over TCP (And How to Build a 3-Stage ACK Loop)

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why Your IM App Still Loses Messages Over TCP (And How to Build a 3-Stage ACK Loop)](./assets-en/cover-16x9.jpg)

> **TL;DR:** TCP only guarantees reliable byte-stream delivery between two OS kernel buffers—it knows nothing about whether your application process crashed or whether a mobile client vanished into a half-open connection. To make instant messaging truly lossless, split the path into **reliable uplink** and **reliable downlink** with a 3-stage application-level ACK loop: **persist locally before sending → persist on the server before returning `SERVER_ACK` → retry with bounded exponential backoff + jitter → persist on the receiver before returning `CLIENT_ACK`**, backed by **sequence-based incremental pull** on every reconnect.

---

## 1. The Classic Misconception: "We Use TCP/WebSocket, So Messages Can't Drop"

Almost every engineer who builds a chat system hits this wall in production:

> *"We're running over TCP and WebSocket. TCP already has sequence numbers, checksums, and retransmissions. How are users still reporting vanished messages?"*

The short answer: **TCP guarantees transport-layer delivery between kernel socket buffers, not application-layer durability.** Once bytes cross into the remote kernel's receive buffer, TCP considers its job done. In production IM systems, two failure modes expose this gap constantly.

### Failure Mode A: Process Crash & "Phantom Delivery"
A client calls `send()` and flushes bytes into its local socket buffer. The remote Linux kernel receives the segment, appends it to the socket receive queue, and immediately returns a TCP ACK. From the sender's network stack, the write succeeded.

One millisecond later, the remote IM gateway OOM-kills, or the message worker restarts before committing the row to the database. **TCP reported success, yet the message never hit disk and vanished silently.**

### Failure Mode B: Half-Open Connections on Mobile Networks
A user steps into an elevator, enters a subway tunnel, or roams from Wi-Fi to 5G. The link drops abruptly before the mobile OS can send a `FIN` or `RST` packet.

From the server's perspective, the TCP socket remains in `ESTABLISHED` state—a classic **half-open (zombie) connection**. If someone sends that user a message during this window, the server happily writes the payload into the dead socket. **Every frame falls into a network black hole** until an application heartbeat times out tens of seconds later.

> **Engineering note on `TCP Keepalive`:** Do not rely on OS-level TCP Keepalive to detect dead mobile clients. Linux defaults `tcp_keepalive_time` to **7,200 seconds (2 hours)**, and carrier NAT gateways routinely evict idle mappings in 2–5 minutes. Always run **application-layer heartbeats** (e.g., bidirectional `PING`/`PONG` every 30–60s, tearing down the session after consecutive missed probes).

---

## 2. Dissecting the Full Path: 4 Places Where IM Messages Die

If you trace a single chat message from the sender's tap to the receiver's screen, message loss clusters at four specific boundaries:

![4 Message Loss Points Over TCP in an IM System](./assets-en/diagram-1.png)

| Loss Point | Typical Trigger | Impact Without Protection |
| :--- | :--- | :--- |
| **1. Client Outbox Loss (Uplink)** | Weak signal, half-open uplink, or OS killing the app right after tap | Sender thinks the message went out; server never sees it |
| **2. Server Process Crash (Internal)** | Gateway returns early ACK and enqueues asynchronously to MQ; broker drops or consumer crashes | Sender UI shows "Sent", but chat history has a permanent hole |
| **3. Half-Open TCP Black Hole (Downlink)** | Receiver is "ghost online" on a zombie socket; server pushes blindly | Server marks push as sent; receiver never gets it |
| **4. Receiver Local DB Loss** | Receiver's network thread reads the packet, then app crashes before writing to SQLite | Message dies in RAM; gone forever after app restart |

---

## 3. The Production Fix: 3-Stage Application-Level ACK + Bounded Retry

The architectural solution is straightforward: **decouple the end-to-end delivery path into two independent reliability loops (uplink and downlink), and enforce one non-negotiable invariant—never send an ACK until the message is durably persisted.**

![3-Stage Application-Level ACK & Reliable Retry Loop](./assets-en/diagram-2.png)

Let's walk through each stage with concrete wire formats, schemas, and code.

---

### Stage 0: Minimal Wire Protocol

Whether you serialize with Protobuf or JSON, your uplink and ACK frames need these core fields:

```protobuf
// 1. Client -> Server: Uplink send request
message SendMsgReq {
  string client_msg_id = 1; // Client-generated UUID/Snowflake; MUST stay constant across retries
  string conv_id       = 2; // Conversation ID
  int32  msg_type      = 3; // Text, image, system, etc.
  bytes  payload       = 4; // Message body
}

// 2. Server -> Sender: Confirmation after durable server-side commit
message ServerAck {
  string client_msg_id = 1; // Correlates with the sender's local SENDING row
  string server_msg_id = 2; // Server-generated global message ID
  int64  seq           = 3; // Monotonically increasing sequence number within conv_id
  int64  server_time   = 4; // Authoritative commit timestamp (ms)
}

// 3. Receiver -> Server: Confirmation after durable local SQLite commit
message ClientAck {
  string conv_id       = 1;
  string server_msg_id = 2;
  int64  seq           = 3;
}
```

---

### Stage 1: Sender Outbox — Persist Locally Before Touching the Network

When a user hits **Send**, **never write directly to the socket first.** Follow this strict sequence:

1. Generate a globally unique `client_msg_id` (UUIDv7 or Snowflake).
2. Synchronously insert the message into local SQLite with `status = SENDING`.
3. Immediately render the optimistic bubble in the UI (with a subtle spinner), then hand the record to an asynchronous send queue.

```sql
CREATE TABLE local_messages (
  client_msg_id TEXT PRIMARY KEY,      -- Generated before send; immutable across retries
  server_msg_id TEXT,                  -- Backfilled upon SERVER_ACK
  conv_id       TEXT NOT NULL,
  seq           INTEGER DEFAULT 0,     -- Backfilled upon SERVER_ACK
  status        INTEGER NOT NULL,      -- 0: SENDING, 1: SENT, 2: FAILED
  retry_count   INTEGER DEFAULT 0,
  next_retry_at INTEGER DEFAULT 0,     -- Next retry epoch (ms)
  payload       BLOB NOT NULL,
  created_at    INTEGER NOT NULL
);
```

If the mobile OS kills the app 5 milliseconds later, the next cold start simply scans `WHERE status = 0` (`SENDING`) and resumes transmission cleanly. The user's message is never lost.

---

### Stage 2: Bounded Exponential Backoff + Jitter on the Sender

If no `SERVER_ACK` arrives within a timeout window (typically **3 seconds**), the sender must retransmit.

Avoid naive `while (true) { sleep(1000); retry(); }` loops. When a gateway briefly hiccups or thousands of commuters exit a subway tunnel simultaneously, synchronized fixed-interval retries create a **thundering herd** that knocks your recovering backend right back offline.

Instead, use **bounded exponential backoff with randomized jitter**, and **always reuse the exact same `client_msg_id`**:

```ts
const RETRY_DELAYS_MS = [2000, 4000, 8000]; // Max 3 automatic retries
const ACK_TIMEOUT_MS = 3000;

async function sendWithRetry(msg: LocalMessage): Promise<void> {
  for (let attempt = 0; attempt <= RETRY_DELAYS_MS.length; attempt++) {
    try {
      const ack = await transport.sendAndWaitAck(
        {
          client_msg_id: msg.client_msg_id,
          conv_id: msg.conv_id,
          payload: msg.payload,
        },
        ACK_TIMEOUT_MS
      );

      // SERVER_ACK received: atomically transition to SENT and record server seq
      await localDb.markSent(msg.client_msg_id, ack.server_msg_id, ack.seq);
      return;
    } catch (_err) {
      if (attempt === RETRY_DELAYS_MS.length) break;

      // Apply ±20% jitter to desynchronize client retry spikes
      const baseDelay = RETRY_DELAYS_MS[attempt];
      const jitteredDelay = Math.floor(baseDelay * (0.8 + Math.random() * 0.4));
      await sleep(jitteredDelay);
    }
  }

  // Exhausted automatic retries: persist FAILED and show manual retry icon in UI
  await localDb.markFailed(msg.client_msg_id);
}
```

---

### Stage 3: The Server Invariant — Persist First, `SERVER_ACK` Second

To shave a few milliseconds off p99 latency, teams are often tempted to return `SERVER_ACK` immediately at the gateway and push the write asynchronously to Kafka or RabbitMQ.

**In an IM system, that is a hard architectural red line.** If a broker drops an un-replicated partition, a consumer crashes on a poison message, or a failover loses in-flight queue entries, the sender's UI already shows "Delivered" while the message is permanently gone—with no clean way to reconcile state.

The server pipeline must execute in this exact order:

1. Authenticate session and verify conversation membership.
2. Allocate a monotonically increasing `seq` for `conv_id`.
3. **Synchronously commit to durable storage** (primary database / WAL).
4. Immediately return `SERVER_ACK` to the sender (uplink loop is now closed).
5. Asynchronously fan out `PUSH` frames to all online devices of the recipient(s).

---

### Stage 4: Downlink ACK & The Ultimate Safety Net — Push for Speed, Pull for Accuracy

When the receiver gets a `PUSH` frame, it must obey the exact same durability rule: **write to local SQLite first, then return `CLIENT_ACK`.** Never ACK from the network callback before the transaction commits, or an app crash right after socket read will silently eat the message.

On the server side, if `CLIENT_ACK` does not arrive within the timeout window (e.g., 5s):
- Retry the push 1–2 times if the socket still appears alive.
- If consecutive pushes go unacknowledged, treat the connection as potentially half-open—trigger an immediate probe or close the socket to reclaim resources.

Above all, internalize this rule of mobile IM engineering:

> **Push is for low latency. Pull is for 100% reliability.**

Under real-world cellular networks, you can never rely on real-time Push alone to guarantee zero message loss. Whenever a client reconnects, wakes from background, or detects a sequence gap (`incoming.seq > local_max_seq + 1`), it must execute an **incremental pull (`GET /sync?conv_id=X&after_seq=local_max_seq`)** to fill every missing hole.

---

## 4. Four Edge Cases to Check Before Shipping

1. **User taps Send while offline or before auth completes:** Still write to `local_messages` with `status = SENDING` and enqueue locally. Once the WebSocket reconnects and authenticates, flush the outbox in order instead of rejecting the user's input.
2. **User taps the red "Retry" icon on a `FAILED` message:** **Never generate a new `client_msg_id`.** Reuse the original `client_msg_id` so that if the server actually committed an earlier attempt whose `SERVER_ACK` was lost in transit, the server can still recognize it as the same message.
3. **Multi-device online sessions:** Track downlink delivery state per `(user_id, device_id)`. Receiving a `CLIENT_ACK` from the user's desktop client does not mean their phone received the message.
4. **Large group chats (1,000+ members):** Sending per-message `CLIENT_ACK` frames from every member creates an ACK storm. In production, large groups switch to **batch watermark ACKs** (periodically acknowledging the highest contiguous `seq`) or **read-fanout** (push a lightweight "new messages available" notify and let clients batch-pull by `seq`).

---

## Up Next in This Series

If you followed closely, a critical follow-up problem should immediately jump out:

> **What happens if the server *did* commit the message to the database, `SERVER_ACK` got dropped on a flaky network, and the sender's retry loop transmits the exact same message again? Does the receiver end up with duplicate bubbles?**

In **Part 2**, we will break down **end-to-end idempotency and deduplication**—combining server-side Redis + DB unique constraints with receiver-side SQLite `INSERT OR IGNORE`.

---

*Written by the AstroIM engineering team (https://astro-talk.org/).*

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/why-your-im-app-still-loses-messages-over-tcp-and-how-to-build-a-3-stage-ack-loop-b6l) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
