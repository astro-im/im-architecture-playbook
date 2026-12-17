# What a 200% login success rate tells you about a load report

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![What a 200% login success rate tells you about a load report](./assets/cover-16x9.jpg)

A historical connection-test report listed 10,000 target connections, 10,000 successful connections, 20,000 effective connections and a 200% login success rate. The inconsistency is visible in the report itself. It gives us a reason to audit the measurement. It cannot identify whether the problem originated in collection, duplicate delivery or a reporting formula.

![Counting one terminal outcome per authentication attempt](./assets/diagram-1.png)

## Choose a population that can be counted twice

For attempt-level login success, define a cohort of distinct authentication attempts and its observation deadline. The numerator is the subset of those attempts that reached a successful terminal outcome. Assign a new attempt ID to a genuine retry. Replaying an event for an existing success leaves the subset unchanged. For a cohort with zero attempts, show that there were no samples. Reporting zero percent would imply someone tried and failed.

Connection establishment, authentication and session occupancy each deserve a measure. A single client can establish TCP and authenticate successfully, producing two valid events on the way to one active session. Count active sessions by their state at a specified time, including exits. Adding the two event counts cannot recover that snapshot.

## Work it out for two users

Suppose the first user's attempt A succeeds. The second user's attempt B fails, then their fresh attempt C succeeds. The attempt success rate is two out of three. Both users eventually logged in, so the eventual user success rate for this two-user cohort is two out of two. Deliver A's success callback twice to the collector. Neither result should change.

Keep that tiny ledger beside the aggregate. It makes the denominator and deduplication key inspectable and gives a reviewer somewhere concrete to look if a chart changes.

## Exercise a timeout before scaling the test

Use a second fixture with four known attempts, two successes, one explicit failure and one timeout at the deadline. The expected attempt success rate is 50%. If the two successful sessions remain open at the observation point, the active session count is two. Check the failure and timeout totals independently. Then replay one successful event and introduce one genuine new attempt. Only the new attempt enlarges the cohort.

An aggregate that passes these checks has a defined interpretation under retry, replay and timeout. The historical run would still need its own raw attempt records to establish exactly how its impossible percentage arose.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
