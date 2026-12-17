# Reconnecting on a train takes more than a new socket

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Reconnecting on a train takes more than a new socket](./assets-en/cover-16x9.jpg)

A passenger taps Send just as the train enters a tunnel. The message stays pending. Other people send replies while the phone has no data path. At the next station, the network returns and the app opens a socket. Two questions are still open. Did the server accept the passenger's original message? Which replies have yet to reach local storage?

## Choose when to dial

The operating system can tell the SDK when an interface disappears or returns. Short bursts of interface changes are common during a handoff. Coalesce nearby events, pause dialing while the system reports no network and let a stable recovery event interrupt a long backoff. Silent loss also needs an application-level signal, such as a missed heartbeat, because the interface can stay up while the service is unreachable.

When a shared gateway recovers, thousands of devices can notice at once. For retry number *n*, draw a delay uniformly between zero and the smaller of the configured cap and the exponentially increasing delay for that attempt. Full jitter spreads the work even when every client started its backoff at the same instant. A TCP open alone is a poor time to reset the failure count. A gateway can accept sockets while authentication is still unavailable.

![Network recovery, reconnect backoff and incremental chat synchronization](./assets-en/diagram-1.png)

## Reattach the account and reconcile both directions

If the service supports session resume, present the valid session credential and wait for the gateway to accept the new connection for that account. Only an authentication or resume success establishes the routing context needed to reconcile messages. A UI can delay a transient warning during a brief handoff while continuing to show which outgoing messages await acknowledgement.

For the incoming direction, start from the last contiguous sequence durably committed on the phone. Fetch the missing interval and merge overlapping deliveries using stable message IDs. For the outgoing direction, read the durable outbox. Resubmit eligible pending items with their original client message IDs so the server can recognize a write it already committed before its acknowledgement disappeared.

## Recreate the missing acknowledgement

Have the server accept a test message, then interrupt delivery of its acknowledgement. Queue two replies while the phone is offline. After resume, inspect the sender's outbox, the server's message count and the local sequence range. The conversation should have one copy of the original send and both replies in order. The moment the socket opened is only one timestamp in that test.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-14-reconnecting-on-a-train-takes-more-than-a-new-socket-4fge) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
