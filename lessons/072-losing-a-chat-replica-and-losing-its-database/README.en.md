# Losing a chat replica and losing its database are different recovery drills

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Losing a chat replica and losing its database are different recovery drills](./assets-en/cover-16x9.jpg)

Two message-service replicas may accept traffic in different places and still use the same PostgreSQL database. A deployment diagram with two boxes looks reassuring until you draw both arrows to that database. A useful resilience rehearsal starts by choosing which arrow, process or dependency is unavailable and which user operations rely on it.

![Comparing one lost replica with an unavailable shared data store](./assets-en/diagram-1.png)

## Remove one service replica from the test topology

Before the exercise, identify registered instances for the specific method being tested. Send marked requests before the replica leaves, while membership and routing converge, and after the remaining replica has settled. Keep in-flight requests distinct from fresh attempts. A newly routed operation can succeed even while an earlier attempt against the departing process has an uncertain outcome.

Observe queueing on the remaining instance and whether it can access the data it needs. Record the first stable interval of sending and receiving. A gateway may maintain an existing socket through the entire exercise while the affected method is temporarily unreachable. Measure delivery and history for the marked requests as well as the connection state.

## Restore the replica, then exercise the shared dependency

In a separate isolated run, use a test substitute that makes operations against the shared database unavailable. List which roles and methods depend on it. Try a read that requires authoritative history and a send that requires a durable write. Record cached reads separately. An old conversation list can remain visible from Redis or a local snapshot while a new history request fails.

A process can report healthy through parts of this interval. Capture the results of each operation and retain IDs whose execution remained uncertain when the client timed out. The database failure can affect both service replicas at once. Routing the same operation to a sibling leaves its dependency unchanged.

## Reconcile the ambiguous operations

After restoring the dependency, read back each marked ID. Count missing messages, duplicates and messages that became visible after the sender's deadline. Keep the observations for the two drills separate. The first measures membership convergence and the capacity of surviving instances. The second exposes the operations that depend on common storage and the data state left by interrupted work.

Record the topology and timing of each rehearsal when you run it. Recovery time and completeness are observations the exercises are designed to produce. The architecture diagram alone supplies neither.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
