# Where a Thousand-Member Group Send Begins to Differ from a Direct Message

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Where a Thousand-Member Group Send Begins to Differ from a Direct Message](./assets-en/cover-16x9.jpg)

Send “The meeting moved to three” to one colleague. Then send it to a group of a thousand. Both requests carry one piece of text. If the group send takes longer, a database counter showing one new message body might look puzzling. Counting bodies answers how much history was written. Finding out who could receive the update requires tracing a different part of the operation.

## Write one message into conversation history

Both paths validate the input, check permission for the particular conversation, identify the message, and give it a place in the conversation's sequence. For a group, a single stored body can serve subsequent reads of group history. Count body writes and their outcomes here. A slow storage call will affect this stage even in a group whose members are mostly offline.

## Identify the people, then their devices

For a direct message, the request already names its target user. Once authorized, it can be routed to that user's active connections. One colleague may have a laptop and a phone online, producing two device destinations for a single recipient. Synchronization to another device owned by the sender deserves its own category in the trace.

For a group message, the group service first determines eligible members under the group rules. Delivery then needs a route for each selected recipient. Keep the counts for candidates, attempted forwards, confirmed device handling, and skipped destinations separately. Record why a destination was skipped when that information is available. An account with muted notifications and an account with no connected device can both report hearing nothing, for different reasons.

![The shared message write followed by direct user routing or group member selection.](./assets-en/diagram-1.png)

## Check live delivery and later access separately

Use a test group with an online member, a member who muted alerts, and a member who will reconnect later. For the muted member, observe the notification behavior and whether the message appears in authorized history. For the returning member, capture its saved history position and inspect the response to its catch-up request. A later successful read establishes access when that request ran. It leaves the outcome of any earlier live forward to the delivery trace.

A thousand members is the scenario size here. To obtain performance figures for a deployment, check which routing path it uses, vary group size and connected-device count, and graph sender response time, storage results, and time to receipt per member separately. Those measurements show which stage changes as the audience grows.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
