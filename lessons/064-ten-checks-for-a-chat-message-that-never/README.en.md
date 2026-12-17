# Ten checks for a chat message that never arrived

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Ten checks for a chat message that never arrived](./assets-en/cover-16x9.jpg)

"Nobody can send" is a reasonable description from someone staring at a spinning message. The on-call engineer needs a narrower claim to test. Start with one failed operation, its time window and an anonymous request ID. Pick a successful comparison if one is available. A single device that still fails after reconnecting and a whole gateway that rejects new sessions point to different next steps.

![Scoping a chat incident, tracing one message and aligning evidence](./assets-en/diagram-1.png)

## Four checks at the edge

First, identify the affected population. Group reports by client version, entry node, device and operation. Second, find the disconnect reason observed at that entry point. Third, check whether the replacement session finished authentication. Fourth, verify that the connection is still usable and belongs to the expected session. A TCP port accepting connections tells you little about the last two checks.

Keep the same sample as you cross into the service. A success from another device can narrow the scope, but it cannot establish what happened to this request.

## Four checks on the business path

Fifth, inspect registration for the requested module and method. If the gateway can reach one method and finds no instances for another, compare the two registration sets. Sixth, follow the work into the queue. An enqueued request still needs a worker to start processing it. Seventh, find either the completed write or the explicit transition into pending persistence. Preserve that distinction in the incident record. Eighth, verify the downstream destination and look for receipt on that device.

These checks turn a vague report into a specific handoff that needs investigation. For example, a durable message addressed to the right conversation can still be missing from a live recipient's view. Keep the successful write as evidence while investigating dispatch.

## Two checks that finish the incident

Ninth, follow any error back to the original caller. Preserve its business error code so the client response can be checked against the decision that produced it. Tenth, reopen the conversation or use a second device to read history. A successful live send after a restart leaves the offline interval untested.

For a rehearsal, compare two methods behind one entry node, then send a marked test message while the recipient is offline. Record which method failed, which message reached storage and whether the returning recipient recovered it. Close the affected window with those user-visible outcomes in hand.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
