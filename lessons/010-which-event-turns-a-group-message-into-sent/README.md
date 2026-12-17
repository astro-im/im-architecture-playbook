# Which Event Turns a Group Message into “Sent”?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Which Event Turns a Group Message into “Sent”?](./assets/cover-16x9.jpg)

Alice posts a change of plans in a group chat. Her client receives an MQTT acknowledgment and then a successful application response. Bob's phone is offline. If Alice's outbox now says “sent,” what could a support engineer establish from those two records? The answer depends on who produced each event and which identifier connects it to the send.

## The gateway acknowledges a packet

For a QoS 1 publish, match PUBACK to the MQTT Packet Identifier for the publish on that connection. In AstroIM's inbound path, the connection handler can acknowledge a well-formed packet before the group service finishes processing the request. That record establishes that the MQTT peer reached the acknowledgment step. To see the distinction in a test, try a group send from a test account whose membership does not allow posting. Inspect the protocol acknowledgment and the application's rejection as separate outcomes.

## The group service accepts a request

The client uses the application's request correlation field to find the callback for this particular send. On success, record the server message ID. In this group-message implementation, the processing path updates a local cache and submits an asynchronous database write before the application responds. The response can arrive while the outcome of that write is still unknown to the caller. A claim that the row committed needs a successful completion record from the persistence operation. Timing the callback measures the wait to application acceptance.

![The identifiers and events used to check MQTT acknowledgment, application acceptance, and device receipt.](./assets/diagram-1.png)

## Bob's device supplies a different piece of evidence

Repeat the send with a member who can post and keep Bob offline. Check Alice's callback while leaving Bob's delivery state unknown. When his phone reconnects, match the server message ID in the history response to the event where the phone handles that message. This time you can say how it reached this particular device. If the product also exposes “read,” check the appropriate read event or conversation read position before applying that label. Background processing can fetch the body long before Bob opens the conversation.

For a bug report, put the Packet Identifier next to its connection, the request correlation field next to its callback, and the server message ID next to the write and device events. The two test cases reveal whether the outbox advances on the right evidence. They also leave room to report facts honestly when persistence is pending or a recipient has yet to reconnect.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
