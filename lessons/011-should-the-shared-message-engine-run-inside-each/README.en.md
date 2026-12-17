# Should the Shared Message Engine Run Inside Each Chat Service?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Should the Shared Message Engine Run Inside Each Chat Service?](./assets-en/cover-16x9.jpg)

A sequence-number bug turns up in both direct and group chat. Both teams also maintain a queue for writes and a reader for message history. Moving those operations behind one network endpoint would put the fix in one place. So would an in-process library. Before choosing a deployment unit, follow one send and identify who makes each decision.

## What can the two callers actually share?

A message engine can assign sequence numbers, queue writes, and read history. Each chat service supplies its tenant, conversation scope, and persistence context. Direct chat still decides who can send to an individual. Group chat still checks membership and selects eligible recipients. Moving these rules into the sequence allocator would force it to understand two permission models just to place a message in order.

Sharing the implementation gives a sequence fix one home. Each caller still needs to adopt a version and run its own compatibility checks. In a staged rollout, record the library version actually running in direct chat and group chat. Verify ordering and history through both public send paths while the versions differ.

![A decision guide covering shared write logic, process ownership, and isolation during a rollout.](./assets-en/diagram-1.png)

## What would justify a process of its own?

Name the owner of writes and recovery. Identify a workload that needs to scale or ship independently. Specify how the new interface behaves when older clients call a newer service. These answers define responsibilities that a separate process can support. They also reveal new failure cases. A local call becoming a remote one means the caller can time out while the result of a write is still unknown. Logging both ends of the request becomes part of operating the feature.

## Exercise the proposed boundary

In staging, roll the group process while continuing to send direct messages. Check both the interruption and recovery of group sends and the observed result of direct sends. Next, exercise a controlled failure in the persistence layer used by both paths and compare their outcomes. A successful direct send during the group rollout establishes something specific about that rollout. The storage test can reveal a shared dependency that the process diagram alone hides.

One module in the build can run inside several processes. A separate JVM can still depend on the same database as its neighbor. For the sequence fix, identify the consumers that need an upgrade. For a proposed service, identify who operates it, what it can scale independently, and who can recover an interrupted write. Those are distinct engineering decisions with distinct acceptance tests.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
