# Put gateway churn, mailbox waits and database writes on one timeline

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Put gateway churn, mailbox waits and database writes on one timeline](./assets-en/cover-16x9.jpg)

A sender reports a long delay. Online connections look steady and the slow-query panel is quiet. Both observations can be accurate. Active sockets are a point-in-time count, and a SQL timer usually starts after a worker has obtained a connection. The delayed request may have spent most of its time outside either measurement.

![Aligning connection churn, queue waiting and execution time](./assets-en/diagram-1.png)

## Align the observations before interpreting them

Choose one affected node, its role and the time window of a small set of test sends. Collect the broker's periodic connection, heartbeat and JVM report for that window. Collect the matching storage pool report and receiver outcomes. Keep the sampling interval visible. If two changes appear in the same coarse reporting bucket, the chart cannot establish which came first.

For the gateway, graph opens, disconnect reasons and handshake results. Partition by source or node where available. A stable total can hide a burst of reconnects when new sockets replace old ones at the same rate. Correlate that burst with the affected samples before assigning blame to the edge.

## Give waiting its own timestamps

At an actor mailbox, record entry and worker start for the same request. Their difference gives queue wait. Record handler duration separately. Depth rises when arrivals outpace completions. That can happen as more work arrives or as each job takes longer. Compare arrival rate, age of the oldest waiting task and successful completions. Mark a missing measurement as unknown when a module lacks the corresponding instrumentation.

At storage, distinguish waiting for a Hikari connection, executing the SQL and waiting in an asynchronous write queue. If borrowing takes longer while query execution stays steady, inspect pool usage and the concurrency of its borrowers. An innocent-looking SQL chart can coexist with real contention for a connection.

## Calibrate the dashboard with two different delays

Exchange test messages at a fixed cadence. In one isolated run, delay a subset of writes using a test double. See whether storage time moves before work backs up upstream. In a second run, reconnect a controlled group of devices while keeping the message pattern fixed. Compare handshake behavior, queue waiting and delivery with the first run.

For each run, keep one sender-to-recipient result beside the internal curves. The purpose of the timeline is to locate the earliest measurable change that explains those messages. Reporting intervals and missing probes set the precision of that answer.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
