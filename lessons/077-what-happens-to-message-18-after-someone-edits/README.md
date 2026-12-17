# What happens to message 18 after someone edits it?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![What happens to message 18 after someone edits it?](./assets/cover-16x9.jpg)

Suppose message 18 says “Meet at the east gate.” Alice edits “east” to “west” while Bob's phone is offline. Another participant may already have quoted the directions or forwarded them elsewhere. To predict what Bob should see, start with the identity of the message each operation targets.

![Original message IDs, edit events and references across conversations](./assets/diagram-1.png)

## Replaying an edit in a direct chat

In the direct-message design, an edit gets the next available sequence in the conversation. This lets Bob fetch the change when he reconnects. The edit carries enough information for his SDK to find the original server message ID and replace its content. Bob still sees one bubble at the original position. The change adds no unread message. If message 18 still supplies his sidebar preview, the preview should now say “west.”

Recall also targets the original ID. Its result and later history both need to describe the recalled state so that a cold start renders a placeholder at the original position. An in-memory placeholder alone can disappear on refresh, revealing the old directions again. One check is to let both sides see a test message, recall it, then restart a client and locate that same ID in history.

## Following references and forwarded content

A quoted reply carries a relationship to a message with a server ID. Try selecting message 18, typing a reply and triggering a send failure. The composer should retain both the text and the quote selection for the retry. A forward has a different destination and identity. Select two stored messages in order and forward them to another chat. The destination should receive one new `FORWARD` message containing both items in the selected order.

A sender also has a server-side delete action. Under this product's contract, success removes the message from both participants' views without leaving a recall placeholder. When a multi-select delete succeeds for the first item and fails for the second, the first success stands. Clearing a device cache has a narrower scope and leaves the server message alone.

During acceptance, record the chat type, operation and client involved. Direct-chat recall has physical-device and cold-start evidence. Editing, forwarding and deletion have differing development and acceptance records. Bob's offline edit test and the two-item forward each need their own result before drawing conclusions about group chats or additional clients.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
