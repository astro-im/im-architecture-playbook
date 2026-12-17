# Returning Unused Message Numbers After Another Node Has Leased a Range

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Returning Unused Message Numbers After Another Node Has Leased a Range](./assets-en/cover-16x9.jpg)

Node A leases 101 through 104 for a conversation. It writes two messages and prepares to shut down. In the meantime, node B leases 105 through 108. If A now sets the global next number back to 103, a future allocator could walk straight into B's range. Knowing which numbers A used is only half the information needed to return the rest.

## What the database allocates

AstroIM's sequence allocator keeps a PostgreSQL row scoped to the application and conversation. The row holds a next sequence and a version. Suppose it starts at 101, version 7. An atomic update reserves four positions and returns the new next value, 105, with version 8. From that result A obtains the inclusive range 101 through 104. Four is the example's lease size. Deployed range lengths are configurable.

Each send can now take a position locally until A exhausts the range. That reduces database calls on the allocation path. When the lease row is first created for an existing conversation, the allocator can use the high sequence in stored history as a seed to avoid issuing an occupied position.

![Allocating a versioned range and conditionally returning its unused tail](./assets-en/diagram-1.png)

## Compare the version when releasing the tail

A consumes 101 and 102, so its first unused number is 103. While version 8 is still current and 103 is below the recorded next value, a conditional update can move the tail to 103 and increment the version. Run a second scenario in which B completes its allocation first. The row now holds 109 at version 9. A's return request includes version 8 and updates zero rows. Repeating that stale request cannot rewind the allocator.

This is a graceful shutdown optimization. A terminated process may never issue the return at all. Its unused 103 and 104 can remain gaps, even though no two live leases overlap. B may also commit message 105 before A commits 102. A sequence reservation and a message body reaching PostgreSQL are distinct events.

Test those properties with two independent database connections. Save the ranges and versions returned by concurrent allocations and check them for overlap. Then delay A's message write until B has committed. Observe commit order directly. Finally, stop A without its shutdown callback and inspect how the history reader handles the abandoned positions. Each observation answers a different question about the same four numbers.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
