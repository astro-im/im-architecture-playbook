# Give a pool sampler and a failed send different log destinations

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Give a pool sampler and a failed send different log destinations](./assets/cover-16x9.jpg)

Imagine fifty connection-pool warnings and one failed send arriving in the same minute. Sorting by severity gives the on-call engineer a wall of WARN entries. The send belongs to a specific request. The sampler describes a time window and can even fail while inspecting a healthy service. The origin of each event tells you where to route it and what claim it supports.

![Routing monitoring and application events while preserving severity](./assets/diagram-1.png)

## Assign a logger to the producer

Application calls, RPC results and business failures go to the application log. Periodic pool snapshots, heartbeat reports and failures inside a sampling job go to the monitoring stream. Both streams can contain a genuine ERROR. Preserve its severity so an operator can still find a broken sampler and a rejected request independently.

The AstroIM logging convention names the producers explicitly. The storage sampler writes through `STORAGE_MONITOR` to `storage-monitor.log`. The broker reports connections and heartbeats through `BROKER_MONITOR` to `broker-monitor.log`. Each named logger has a dedicated appender. With `additivity=false`, an event handled there stops before the parent logger can append the same event to the application output. Check the deployed configuration for each module, since a convention alone cannot establish how a particular artifact routes logs.

## Join the two streams during investigation

Put an anonymous trace identifier on the failed request. Label each periodic sample with role, observation window and metric state. Compare the relevant samples with the request's timeline. If pool pressure was present during a send failure, follow that request through checkout to see whether it actually waited or timed out. Other requests in the same window may have completed normally.

Keeping the originals also preserves the two distinct support questions. A missing sample needs investigation into observability. A known request failure needs a business outcome and a caller response.

## Test the appender all the way to the reader

Make a test sampler emit one controlled error. Check for exactly one matching event at the expected destination and zero copies in the business stream, error output or unintended console sink. Next, run a marked business request that returns a rejection while the sampler is active. Its original severity and request result should remain queryable through application logging.

Finally, query both events through the log reader used by the on-call team. A correctly written local file can still be absent from the collector's inputs.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
