# Trace a missing chat message without searching its contents

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Trace a missing chat message without searching its contents](./assets-en/cover-16x9.jpg)

A support report says a message disappeared. The sender's device has a local record of pressing Send. That establishes an intention. The next question is whether the gateway saw any of its attempts, and under which identifiers. Searching for the text is a poor join strategy. Two messages can have identical text, while one retry can leave two entirely different request IDs.

![Joining operation and attempt IDs from the device through storage and history](./assets-en/diagram-1.png)

## Keep the mapping as the identifiers change

Record an anonymous logical operation ID on the client. Give each network attempt a distinct request ID and record when it happened. At ingress, link that attempt to the work handed to the business service. If the server assigns a message key for persistence, keep the mapping from operation to attempts to message key. With these joins, a report can describe the transaction without exposing message contents or account details.

Take the business path one decision at a time. Did validation accept the request? Did routing find a handler? Which destination was selected, and was a write task submitted? A rejection with a known result, a task awaiting execution and a completed database write have different implications for the recipient.

## Check the message store independently

Look for a completion record under the mapped business key and read authoritative conversation history. The tracing service can batch spans into ScyllaDB and use Redis to accelerate lookups. A delay in either part of that observation path can leave a recent span temporarily unsearchable. The application message and the span describing its write are separate records.

If history contains the message, compare the expected recipient's online delivery and catch-up position. A recipient who was offline may correctly discover the message only after reconnecting. If history is empty and there is no durable completion evidence, return to the submitted task and its result. Record which stage remains unknown.

## Try two cases with an answer you can check

First, send one marked synthetic operation with two attempts. Find both ingress records and count the durable messages under its business key. Then send while the recipient is offline and compare its later history with the sender's record. In a separate run, delay trace collection for a known successful exchange. Reopen the conversation and check that actual receipt remains verifiable while the span is missing. These controls distinguish absent business data from a gap in observation.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
