# Following the references a disconnected client leaves behind

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Following the references a disconnected client leaves behind](./assets/cover-16x9.jpg)

Resident memory can stay high after the last socket closes. An allocator may keep pages for reuse, and a warm worker pool has every reason to survive the quiet period. A better reason to investigate is a staircase. Run the same population of clients through connect, authenticate, exchange and disconnect. Give each round the same idle interval. Look for resources that accumulate from one quiet interval to the next.

![Comparing connection cycles, following live references and releasing resources by generation](./assets/diagram-1.png)

## Find the owner of the growing resource

Plot active connections, live heap and process resident memory together. If the live heap grows at comparable points after collection, compare object counts and follow a retaining path to a GC root. A connection index, scheduled task or parent actor can explain why a disconnected channel still has an owner. A stable live heap alongside growing resident memory calls for a different inventory, including direct buffers, threads and open file descriptors.

Give each resource its own release condition. The channel leaves the index on close. A timer finishes or gets cancelled. A borrowed database connection returns to its pool. For each condition, ask which callback runs when a handshake fails halfway or an asynchronous operation ends in error.

## Count the two kinds of worker separately

An earlier actor lifecycle investigation identified temporary workers that lived beyond their job. The cluster actor can also map many business keys onto a fixed number of slots and reuse the resident worker in each slot. Changing business keys at constant concurrency should eventually warm those slots. Counting every resident as a leaked temporary worker would point the investigation at healthy objects.

Repeat the workload with both populations visible. Look for a stable resident population and temporary workers that complete on success and failure. Record the owner of any temporary instance that survives successive idle windows.

## Reconnect while the old close is pending

Bind a second connection for the same user before releasing the first connection's delayed close callback. Cleanup needs the old connection's identity or generation. If it unconditionally removes the user's current entry, it can evict a perfectly good replacement.

Send a message over the new channel after the delayed close. Verify delivery and then check that the old index entry, timers and temporary work have drained. This gives the investigation two observable outcomes, safe replacement and eventual release, without guessing how far resident memory ought to fall.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
