# Where did the write wait? Timing an actor mailbox and a database pool

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Where did the write wait? Timing an actor mailbox and a database pool](./assets/cover-16x9.jpg)

A write endpoint's P99 jumps while database CPU barely moves. The handler spent longer serving someone, but a database CPU chart cannot say how long that request waited to begin. Pick one anonymized request from the slow tail and a normal request to the same method in the same window. Follow both through the points where ownership of the work changes.

![Timing the actor mailbox, pool checkout and start of SQL](./assets/diagram-1.png)

## Put six marks on a single request

Record actor enqueue, handler start, pool checkout requested, connection acquired, SQL start and SQL finish. The intervals between these six marks tell you how long the message waited in the mailbox, how long the handler prepared to borrow, how long it waited for the pool, how much work it did with the connection before sending SQL and how long the statement ran. Add gateway arrival and reply to see the surrounding route and response intervals.

Use elapsed times measured on a common clock within each stage. Find the first segment that expands for the slow sample. Adding independently computed stage P99s cannot reconstruct end-to-end P99. The request at the tail of the mailbox distribution may be ordinary by the time it reaches SQL.

## Follow the delay as it spreads

When arrivals stay level and checkout wait rises first, inspect borrowed connections, waiting threads and checkout timeouts. A worker waiting for a connection may still occupy execution capacity. Requests behind it start spending longer in the mailbox, so both charts can eventually look bad. If statement execution stretches first, inspect slow queries, locks and storage pressure. If handshakes and ingress errors rose before either queue changed, investigate the entry node.

Keep incomplete attempts on the timeline. A checkout that expired provides a measured wait and a failure, even though there is no statement duration to plot for it.

## Produce two recognizable traces

In an isolated run, reduce test pool capacity or delay a borrowed connection's return. Keep the SQL workload steady. The expected signature is a longer checkout interval with potentially unchanged statement duration. Restore the baseline and extend one test actor's work while leaving the pool configuration alone. Look for later requests waiting between enqueue and handler start.

Save one ordinary and one slow trace for each case. Those comparisons let an operator explain which queue first delayed the sample and which queue grew afterward.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
