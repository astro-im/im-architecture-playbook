# What to measure while a chat cluster carries real traffic

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What to measure while a chat cluster carries real traffic](./assets-en/cover-16x9.jpg)

A chat server can accept a message promptly and leave the recipient watching an empty conversation. The write timer stopped before the fan-out worker even picked up the message. A convincing load test needs two clients that can tell you when delivery completes, and enough other clients to make that delivery compete for resources.

![Client send, the delivery path and the first visible message on the recipient](./assets-en/diagram-1.png)

## Read four signals together

At each gateway, plot active sockets alongside opens and closes per second. The total can hold steady while thousands of clients replace old connections. File descriptors, resident memory and handshake latency help explain the cost. On the message path, compare persistence and client delivery percentiles, including the slow tail. Add acknowledgment timeouts to catch sends that never produce a latency sample.

Next, look at actor mailbox depth and consumer lag. A widening gap between write time and delivery time gives you a reason to inspect the downstream queue. On the client side, count requests for missing sequence numbers and messages discarded as duplicates. Successful repair can keep conversations looking healthy while a delivery problem grows. A pair of timestamped probe clients exchanging direct and group messages across regions gives these four views a common event. Account for clock error when timing across devices.

## Give the connections different jobs

One illustrative mix has 80% of clients maintaining idle connections, 15% exchanging direct or small-group messages, and 5% active in a few large rooms. These proportions describe a test design. Choose the actual mix from the traffic you want to support. Idle clients exercise memory, sockets and heartbeats. If one socket costs 16 KB, 500,000 connections are about 8 GB. A 12–20 KB range puts that same count between about 6 GB and 10 GB, so measure resident memory before setting an alarm. A small group of prolific senders in a popular room can consume much of the outbound bandwidth. A slow percentile is a share of requests, not a share of daily users.

Check the load generators' available ports and file descriptors as well as the gateway's. A flat connection curve means little until you know which end stopped opening sockets.

## Reconcile delivery through recovery

In a controlled test environment, observe reconnect spacing after a gateway interruption, then check authentication latency as the clients return. An actor restart exercises a different path. Verify that the replacement resumes the conversation sequence from durable state. A lossy client link adds retries and missing-range reads to the mix.

Record expected recipients for each send. After recovery, compare their delivered IDs, duplicate counts and sequence order with the send log. A matching set catches missing IDs. Counts and order catch two mistakes that set equality quietly discards.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
