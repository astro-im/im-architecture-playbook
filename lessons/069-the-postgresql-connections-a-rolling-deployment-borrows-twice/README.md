# The PostgreSQL connections a rolling deployment borrows twice

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The PostgreSQL connections a rolling deployment borrows twice](./assets/cover-16x9.jpg)

A service runs happily with two replicas and a database pool of ten connections per process. During a rollout, two new processes start while the old two are still draining. The final replica count is still two. For part of the release, four pools can reach the same PostgreSQL primary. That interval is where an apparently modest configuration can run out of room.

![How overlapping old and new pools draw on one database connection budget](./assets/diagram-1.png)

## Draw the budget at the database endpoint

List the destination of every pool used by every process role. A single service might have separate read and write pools. If both connect to the same database instance, both maxima belong in that instance's budget. If their targets differ, calculate each target independently. Include background jobs, backup and migration connections, maintenance sessions and room to investigate a degraded rollout.

In the two-old, two-new example, four pools times ten gives an application allowance of 40. Add eight planned background connections and six for operational headroom. This illustrative budget comes to 54 for the primary. Pools that open on demand can show far fewer live sessions during a quiet release. That measurement and the configured maximum answer different questions when the next batch starts under traffic.

## Count a draining process until its pool closes

Stopping new traffic to an old replica leaves existing work and connections intact. A borrowed connection may still be serving an in-flight request. An idle pool may remain connected until shutdown. Record deployment concurrency and how long old and new processes coexist. A calculation based on the target replica count quietly assumes the overlap lasts zero seconds.

Take three snapshots in a test rollout. Before replacement, count the processes, their effective pool limits and sessions at the database. Repeat during overlap and after the old processes exit. At each point, distinguish open database sessions, sessions doing work, pool checkouts and waiting borrowers. Compare sources reported by PostgreSQL with the roles in the budget.

## Let release of capacity govern the next batch

During a small-batch rehearsal, keep observing after the old process leaves the traffic rotation. Advance when the database shows the expected capacity has returned and the next batch fits with the reserved allowance intact. Record the observed peak and the configured overlap bound separately. Those numbers explain both what happened during this rollout and what a busier rollout could demand.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
