# A PUBACK arrived. Why did the chat send still fail?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A PUBACK arrived. Why did the chat send still fail?](./assets/cover-16x9.jpg)

The trace for an outgoing message has two entries a few milliseconds apart. The gateway acknowledges the MQTT publication, then the messaging service rejects the send. If the UI changes the bubble to “sent” at the first entry, the second looks like a contradiction. The two responses actually describe different decisions by different components.

## Follow the acknowledgement to its peer

For a QoS 1 PUBLISH, the sender uses the Packet Identifier to match PUBACK to the current MQTT exchange. In this gateway, QoS handling can acknowledge the incoming publication before the downstream business handler finishes. A successful transport exchange can coexist with a business refusal, for example when an authenticated account no longer has permission to send to the conversation. The transport peer can only report the result defined for that hop.

QoS 1 can involve duplicate delivery. Assign a stable business message identity when repeated attempts should refer to the same send. Packet identifiers have a shorter scope and can be reused across exchanges. Comparing them across devices or reconnects is a poor way to count distinct chat messages.

![Transport acknowledgement, business response and recipient-side evidence](./assets/diagram-1.png)

## Decide which event moves each UI state

The messaging handler checks the operation's domain rules and returns acceptance or a business error. The SDK looks up the waiting request with its application correlation ID. Use that result for the outgoing state the application defines as accepted. If durable storage is an independently asynchronous step, establish where that commit is observed before exposing a stronger guarantee.

The recipient device may be offline for the entire send. It can later obtain the body from synchronization or history and record that fact against the message's durable identity. A read marker requires its own conversation and reader context. A phone that has stored a message while another conversation is open can provide evidence of receipt without any accompanying read event.

## Run two sends with different outcomes

First, issue a correctly formed request from an authenticated test account for which a normal business rule denies sending. Pair the transport response by packet ID and the business refusal by request ID. Next, permit the send while keeping the recipient offline. Capture acceptance, reconnect the recipient, load history and finally open the conversation to advance reading progress. Record which component observed each event. Matching identities across the traces is more reliable than lining up wall clocks from separate devices.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
