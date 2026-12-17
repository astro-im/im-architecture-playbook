# Three callers, one connection probe, three deadlines

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Three callers, one connection probe, three deadlines](./assets/cover-16x9.jpg)

A resumed app refreshes its inbox, an open group and its synchronization cursor at once. All three call `ensureConnection`. The account ends up online and every view updates. You can still have shipped a bug that ran three handshakes in parallel. A final connection snapshot hides both the excess work and the order in which individual callers completed.

## Share the work within one session generation

The first eligible caller can own a connection attempt or health probe. Other callers checking the same generation attach to that work. They carry their own deadlines. The inbox might give up after two seconds while a sync task is willing to wait fifteen. Removing the short waiter should leave the shared operation available to the longer waiter. A caller for a new login generation needs its own context.

For a health check, hold the matching PONG until the short deadline passes. At that instant the first caller should already have a terminal result. Release the PONG before the long deadline. Only the still-eligible waiters can benefit. Record both waiter results and the count of underlying probes, because one successful PONG alone says nothing about how many probes were launched.

![Shared connection work and independently settled waiters](./assets/diagram-1.png)

## Describe an expected trace

A golden trace is a saved sequence of expected events under fixed inputs. Give the connector and clock deterministic behavior. Start three same-generation requests while the first connection is pending. Assert one physical attempt, attach events for the other callers, one completion for each caller and the expected final snapshot. Record the initiating session on the underlying work so a late completion can be attributed after a logout.

Now repeat with authentication failure. Every eligible waiter should settle, and the finished operation should release its registry entry. The next legitimate attempt must be able to create fresh work. Otherwise an old rejected promise can make a healthy session look permanently unavailable.

## Test after the last callback

Destroy the session with an outstanding timer, capture the terminal snapshot and advance the clock. No old timer should initiate a new connection or overwrite a later session. Keep event counts as well as the snapshot for this case. A client could reconnect briefly and close again, ending in exactly the same state. Device integration tests can then investigate real scheduling jitter without having to rediscover which event sequences are legal.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
