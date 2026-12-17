# One direct-message forward can reach a user with two devices

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![One direct-message forward can reach a user with two devices](./assets/cover-16x9.jpg)

Alice sends a photo to Bob. His phone is online and his desktop is asleep. The application already knows Bob is the intended recipient. Building a list containing only Bob, iterating over it and wrapping the photo in a per-user forwarding request tells the gateway nothing about his devices. The gateway still needs to resolve Bob's available connections.

## Dispatch on what the handler already knows

After the direct message has gone through its write path, the default handler checks the conversation type. For a single chat, it can select `SingleChatDirectForwardStrategy`. The strategy checks the target in the message metadata and hands the enriched message to `MessageForwarder` once. The registry selects the strategy suited to this type of conversation. It can do that without sending every direct message through the general recipient-list resolver.

A successful strategy result of `forwardCount=1` therefore has a precise unit. One forwarding request targeted Bob. The number would still be one if both of his devices were online. When target metadata is missing, the strategy can skip the send and return zero. The normal application entry may reject such an input earlier, so use a synthetic object to test that strategy branch directly.

![Direct chat can route a stored message using the known recipient](./assets/diagram-1.png)

## Follow the photo beyond the forwarding request

Give the phone and desktop distinct test identities, keep the desktop disconnected, and send the photo through the normal application entry. Capture the server message ID, the target handed to the forwarder and the number of recipient-list lookups. On the phone, check whether the photo arrived under that ID. When the desktop reconnects, trace the history or synchronization path and verify that it can display the same message. Any synchronization to Alice's other devices belongs in a separate observation.

For a group control case, use a room with known active membership. The group service starts with the group identifier and resolves the eligible users before dispatch. Record candidate members, selected users and endpoint arrivals as separate counts. To evaluate the direct-chat change, compare member-resolution calls and routing time for equivalent sends. Strategy selection tests can show which messages match the direct path. A normal-entry trace can show what work that path saves, and the two-device test can establish what Bob actually received.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
