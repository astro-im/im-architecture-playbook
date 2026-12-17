# Three chat messages, four attempts and a success rate you can explain

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Three chat messages, four attempts and a success rate you can explain](./assets/cover-16x9.jpg)

Send three synthetic messages, A, B and C. A succeeds on the first try. B times out once and succeeds on retry. C remains unconfirmed at the reporting deadline. The sender made four attempts. Two of the three logical messages reached confirmed success. Both numbers belong on the report, with enough detail for someone else to reproduce them.

![Counting attempts, acknowledgments, delivered messages and users](./assets/diagram-1.png)

## Choose the event before choosing the graph

A gateway can count each incoming attempt. A business service can count acknowledgments. Storage can count completed writes, and a recipient can count first displays. Each series measures throughput at a different point. A retry adds an ingress event. Counting it again as a second completed logical message inflates the business result. Preserve a stable anonymous message ID across attempts, with a separate identifier for each attempt.

The same distinction applies to people coming online. Active connections are a snapshot. New connections per second count events in a window. Online users require deduplication across devices. A second phone can raise the socket count without increasing the number of people present. Label each graph with its unit and the population it covers.

## Decide when the outcome settles

For the three-message example, report confirmed logical success as two out of three at the deadline. Keep C in the population. If it eventually arrives, record when that happened and identify the reporting window used to count it. A server reply, durable write and first display may each deserve a separate success figure. A second display of the same ID is valuable evidence for a duplicate counter.

## Give latency two endpoints

Use a monotonic clock for intervals inside a process. For one-way delivery across devices, the sender's and recipient's clocks need adequate synchronization. When their offset is uncertain, time an acknowledgment round trip on a single observer and label its endpoint. Pair that with per-service timings and an independent observation of receipt.

Publish latency percentiles for the observations that completed alongside the number that timed out. A slow period that produces fewer completions can make a successful-samples-only latency graph look better. Keep the four attempt records, three logical IDs and receiver observations from the small test as a fixture for the dashboard. Its arithmetic should still work after the next instrumentation change.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
