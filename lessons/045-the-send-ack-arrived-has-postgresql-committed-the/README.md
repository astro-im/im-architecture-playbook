# The Send ACK Arrived. Has PostgreSQL Committed the Message?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The Send ACK Arrived. Has PostgreSQL Committed the Message?](./assets/cover-16x9.jpg)

Message M8 appears in a node's recent-message cache. Its sender already has an acknowledgment. If the process exits now, where could a fresh process read M8? A useful answer begins by identifying the send entry point. AstroIM's shared persistence engine and its group-send implementation both schedule background work, but they do it in different places.

## Put a message ID on the queue timeline

The shared engine uses a bounded in-process queue and writes messages to PostgreSQL in batches. The engine tracks accepted, processed, failed and dropped work. Queue depth can explain why a worker is running behind. Even a perfect set of counters cannot tell you whether one specific message committed. Carry the same business identity from the original request through the local L1 write, acceptance into the queue, worker execution and database row.

On the group path, the service writes to L1 and submits the repository call to an executor. The outer flow can then send its ACK. A fast executor might finish the write before the ACK leaves in one run. That observation alone tells you little about what the caller waits for when the database is slow. The dependency in the call path determines the contract.

![Local visibility, queued work and a committed PostgreSQL record](./assets/diagram-1.png)

## Run the reader after each boundary

In an isolated test, pause the background consumer and submit M8. Check whether the sending node can read it locally. Use an independent database connection to look for the same identity. Record queue acceptance and worker start separately so you can explain a missing row. Release the consumer and check when the committed record becomes visible.

To extend the exercise across an application restart, run it twice. Stop once with the task pending and once after confirming its commit. Query from a fresh process in each case. Keep client resends identifiable. A row created by a later resend can otherwise look like a successful replay of the original pending task.

The shared path updates a Redis message index after the PostgreSQL write succeeds. If the row is present while the index lags, inspect index progress and the pull path's database fallback. Report those outcomes separately. The application WAL proposal would add another possible source of pending work, but any claim that M8 can be replayed from it requires evidence that this particular entry point wrote a readable record.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
