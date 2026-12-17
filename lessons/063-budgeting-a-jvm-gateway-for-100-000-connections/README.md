# Budgeting a JVM gateway for 100,000 connections

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Budgeting a JVM gateway for 100,000 connections](./assets/cover-16x9.jpg)

Suppose a gateway needs to carry 100,000 long-lived clients. Assigning most of the container's memory to the Java heap answers only one part of that capacity question. Netty needs direct buffers. Threads need stacks. The JVM uses metaspace, and the process has a file descriptor limit that heap tuning cannot move. Start by recording the limits the running process actually sees.

![Memory beyond the heap, staged load and workload-specific storage sizing](./assets/diagram-1.png)

## Price an additional connection

Measure an idle gateway, then increase the online population in steps while holding message size and send frequency constant. At two neighboring steady states, subtract the lower resident set size from the higher one. Divide by the difference in online connections. That is a local estimate of incremental memory per connection for this workload. A different payload or allocator state can move the estimate.

Record live heap after collection, direct buffer usage, thread count and open descriptors at the same points. These readings explain changes in resident memory. Adding dashboard totals can double-count shared or reserved memory. Keep the observed resident set alongside the individual measurements and identify the resource closest to its limit.

## Account for workers that stay warm

A gateway connection and a business worker have different lifetimes. An actor cache can map many business keys to fixed shard slots, where each slot reuses a resident worker. Increasing the slot count can shorten mailbox waits and also increase the number of workers the process keeps alive. Sample active slots, mailbox waiting time and temporary workers to see what the change bought.

Split capacity results by role. The connection tier carries open sockets and buffers. A message-processing node also carries work queues and persistence traffic. Record the backend actually enabled during the run, its topology and the backup arrangement. ScyllaDB is an available storage option in the design. Its presence in the configuration documentation does not establish which database served a particular test.

## Measure the peak on the way back

At a fixed online population, compare idle heartbeats with a steady stream of fixed-size messages. Next, have a controlled subset reconnect. Record the allocation peak and the post-recovery baseline alongside failures. Independently read back the test messages through the configured store. The resulting report can explain which limit approached first and under what traffic. The 100,000 figure remains the planning target until a run actually reaches and verifies it.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
