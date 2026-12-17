# Which Cache Returned the Old Group Role?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Which Cache Returned the Old Group Role?](./assets/cover-16x9.jpg)

An operator promotes a member to administrator. The member details endpoint shows the new role. Another process still lists the same person as an ordinary member. A dashboard showing a high cache hit rate could be perfectly accurate during this incident. To explain the discrepancy, identify the exact object and copy that answered each request.

## Give the key enough scope

Suppose two applications both have a group named G7. One uses G7 for support, the other for delivery. AstroIM's key naming convention starts with the application identifier, then identifies the module, object and kind of data. A group detail record and a member collection each need an identity, even when they belong to the same group. Check the local key as well as the shared Redis key. Warming one tenant, changing its group name and reading the other tenant gives you an observable isolation test.

![Local cache ownership, invalidation and tenant-scoped keys](./assets/diagram-1.png)

## Time a refresh from the reader's side

Some callers keep local values with normal expiry. Others configure read-triggered asynchronous refresh for data such as frequently consulted configuration. With a value already cached, the first read past the refresh threshold can receive the previous value while a load runs. A failed refresh can leave the old value available. Record the returned version, refresh start, refresh outcome and the first subsequent read that sees the new version. The configured interval alone cannot tell you how long a particular reader saw the old configuration.

Follow a miss through the actual call site, too. A process with local caching only invokes its loader on a miss. A caller with a shared layer might satisfy that miss from Redis without touching the database.

## Repeat the role change from two processes

Warm the member detail on one node and the roster on another. Change the test role, record the successful database write, then read both endpoints again. Log the tenant, object, layer and returned version for each. If only the writer's node sees the change, check the second node's local copy and whether it received an invalidation. If both nodes read the stale roster from Redis, examine the collection key that the update actually evicted.

This exercise measures visibility for a specific reader. An acceptable stale window for a group label may be unsuitable for a permission decision. Establish the requirement with that decision's owner, then verify the deployed refresh and expiry settings against it.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
