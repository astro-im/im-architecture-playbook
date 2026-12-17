# One Chat Screen, Three Different Kinds of State

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![One Chat Screen, Three Different Kinds of State](./assets-en/cover-16x9.jpg)

Alice sends Bob a message while his desktop shows him online. Two weeks later he opens the conversation on his phone. The message is still there. The desktop connection is long gone, and the unread count may have changed several times. Each part of that screen has a different owner and a different lifetime.

## Where the message lives

Give a test message a recognizable identifier. Record the application, conversation and message sequence. On AstroIM's ordinary direct-message pull path, the authenticated user and peer determine the conversation. The PostgreSQL repository queries messages within that scope. Group history takes a separate path through the group message table and its group sequence. The reader's history permissions still apply in either case.

A recent message can also be available in the process's local L1 cache. Redis supports indexed reads. Since persistence can run asynchronously, a local hit proves the node saw the message at that time. Reading the committed row through an independent PostgreSQL connection establishes a different fact. If Bob still cannot see it on his phone, look at that device's pull position and whether it applied the response.

![Durable history, per-user conversation lists and device reachability](./assets-en/diagram-1.png)

## Whose conversation list?

Alice and Bob each have a row representing this conversation in their own list. The preview, unread count and placement belong to a user's view. Have Alice pin the conversation. Query both users' lists with the appropriate application and user identity, retaining each row's sync position. Alice's list can move while the latest message sequence stays fixed. Redis can participate in allocating list positions, while the persisted conversation row carries the state a later reader can retrieve.

## Which device is online?

Connect Bob's phone and desktop, then sign out of just the desktop. Record the desktop session, its gateway node and the time of the disconnect event. Check whether its route was cleared and whether the phone is still reachable. Routing information can take time to propagate. A screenshot taken before the disconnect cannot establish where a new delivery can go now.

Finally, use the authorized phone to request the original message. A history row, a list watermark and a live device route explain three independently observable outcomes. This also keeps optional archive or tracing components out of the explanation until you find them on the deployed read path.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
