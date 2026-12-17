# A Message WAL Has Two Positions Worth Recording

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A Message WAL Has Two Positions Worth Recording](./assets/cover-16x9.jpg)

A worker commits message M17 to PostgreSQL and exits one instruction before saving its progress. When the replacement worker starts, it finds M17 in the log again. That second delivery is an ordinary consequence of keeping the database write and the checkpoint separate. A recovery design needs to say what happens to M17 on both passes.

AstroIM's shared message engine already queues work asynchronously and writes batches to PostgreSQL. Its application-level write-ahead log (WAL) is a separate design for retaining pending work across a process restart. PostgreSQL's own WAL covers changes submitted to PostgreSQL. A message waiting in an application queue has yet to reach that point.

## Follow M17 across the flush

The proposed log record contains a stable business identifier and enough information to perform the write. Appending it gives the writer a log position. An operating system accepting those bytes and a batch reaching its specified disk synchronization point are separate observations. Batching spreads the cost of a flush over several messages. It also leaves records waiting for the batch. Document which event the sender's acknowledgment waits for and trace it against M17's position.

![Proposed application WAL, batched flush and consumer checkpoint](./assets/diagram-1.png)

For a restart drill, stop a test process after synchronization and before the database write. Reopen the same readable storage, record the position selected by the new consumer, and look for M17 there. Verify the eventual committed row through a separate database connection. Keep the failure model in the report. A successful restart with an intact disk says little about losing that disk.

## Inspect the second delivery

Move the interruption to the window after commit and before checkpoint. On replay, a uniqueness constraint might report an existing key. Compare the stored identity and relevant contents with M17 before treating the conflict as an already completed write. A different message colliding on that key needs investigation. Check any downstream index and callback for duplicate effects as well.

Track both the last synchronized log position and the last position accounted for by the consumer. If the checkpoint advances past a failed entry, its identifier, retry status and eventual disposition should remain discoverable. Watch the gap between positions while PostgreSQL is unavailable, alongside free log space. That evidence informs the policy for admitting more writes near capacity. Claims about a deployed sender's durability or latency require evidence from its actual acknowledgment path and storage configuration.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
