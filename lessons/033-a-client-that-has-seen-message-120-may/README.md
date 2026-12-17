# A client that has seen message 120 may only acknowledge 114

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A client that has seen message 120 may only acknowledge 114](./assets/cover-16x9.jpg)

Suppose 1,000 connected members receive 100 messages a second in one room. Sending and acknowledging every message individually produces 100,000 application frames in each direction per second. Even tiny messages need framing and dispatch, and a phone that commits and repaints once per message can fall behind while its network connection looks healthy. The two directions of traffic offer different opportunities to save work.

## Batch on the way down

Give each connection a buffer for ordinary group traffic. One example flushes as soon as its oldest item has waited 40 milliseconds, the buffer contains 20 messages, or it reaches 24 KB. A short quiet conversation pays at most the configured batching delay under normal scheduling. A burst of larger messages reaches the byte limit first. Urgent signals such as recalls and direct mentions can bypass the buffer.

Inside the batch, retain each message's conversation and sequence. The receiving client writes multiple messages in one SQLite transaction and refreshes the view after commit. Frame order only describes transport. The durable sequence numbers tell the client which parts of a conversation it can acknowledge.

![The gateway coalesces messages and the client reports contiguous progress](./assets/diagram-1.png)

## Report the prefix that survived the transaction

Start with everything through 100 stored locally. The next transaction saves 101 through 114 and 116 through 120. The largest number in the database is 120, but a cumulative receipt for 120 would tell the server it could stop helping the client recover 115. Report 114. Pull the missing position, commit it, and advance the watermark directly to 120. This receipt tracks local delivery. Opening the conversation is a separate event.

A client can coalesce progress for one to three seconds, send sooner after 50 pending messages, and flush on backgrounding when the connection permits. With 1,000 clients reporting solely on a two-second timer, the arithmetic gives 500 reports per second. The count threshold, reconnects and lifecycle flushes change that figure. On the server, accept a higher watermark atomically, mark it dirty and batch the database writes, for example every 30 seconds.

A reliable acceptance test withholds 115, delivers a later batch, then supplies 115 through history pull. Record the committed positions, the two watermarks and the server's stored value after a delayed copy of the first receipt arrives. Passing the test means the client can recover the missing message and a late packet cannot undo its progress.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
