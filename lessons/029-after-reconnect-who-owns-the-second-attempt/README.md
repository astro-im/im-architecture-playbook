# After reconnect, who owns the second attempt?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![After reconnect, who owns the second attempt?](./assets/cover-16x9.jpg)

A passenger sends a chat message while changing networks. The send stays pending, the connection recovers and two writes appear in the gateway trace. Were they two attempts to deliver one logical message, or did two components independently decide to retry? You need both an owner for the retry and a business identity that survives it.

## Recover the session before replaying work

The connection coordinator first needs to classify the close. A transient loss can leave the current session eligible to resume. Sign-out or an invalid session ends the authorization under which old requests were made. On a recoverable loss, some ordinary replayable requests can return to the scheduler's queue. A writable replacement transport is only the first milestone. Wait until the right user session is ready before releasing queued business work.

A deterministic test can place an eligible query in flight, close the transport and enqueue another query while offline. Bring up the replacement socket and pause before session readiness. Inspect the write count at that boundary, then complete authentication and observe which intents become eligible and in what order.

![Connection-managed replay and message-layer outbox retry](./assets/diagram-1.png)

## Hand managed sends back to the outbox

A visible outgoing chat message has a lifecycle beyond an individual RPC. In the JS design, sends marked for managed retry hand the failed attempt back to the message layer. The outbox can update the pending bubble, apply its own budget and decide whether to try again. A connection-level replay of that same managed operation would create a second owner and an extra write.

A fresh business RPC attempt can use a fresh correlation ID for its reply. The logical message must retain the identity the server uses for deduplication. The previous attempt may already have committed before its reply went missing. Following that stable client message ID to one stored server message gives much better evidence than comparing the two request correlation IDs.

## Verify ownership as well as delivery

Record who initiated a second write, the session generation and both kinds of identity. Run the recoverable query and the managed send separately. For the latter, interrupt the first reply after acceptance and check the outbox, server record and recipient copy after recovery. Finally log out while the queue is nonempty and sign in as a different test user. Old callbacks should finish under the old session and none of its pending operations should be written for the new account.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
