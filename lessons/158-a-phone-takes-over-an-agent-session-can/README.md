# A phone takes over an agent session. Can the desktop's old approval still run?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A phone takes over an agent session. Can the desktop's old approval still run?](./assets/cover-16x9.jpg)

A user clicks Approve on a desktop just as it drops offline. They open the same agent session on a phone and take control. Then the desktop recovers and its queued approval finally reaches the server. The desktop really did send the request first. At the time the server can act on it, someone else holds the controls.

AstroIM's proposed cross-device handoff protocol treats that ordering as a server decision. It is an exploratory design. The following scenario specifies what a future implementation would have to demonstrate at the executor as well as on the two screens.

## Give a session a current controller

Device registration identifies the connected node. Session routing locates the running task. A control lease determines which device can send, approve or stop work on that task right now. An observer can subscribe to progress without holding that lease. A single “device online” flag cannot express the desktop's ability to read an outcome that it no longer has permission to change.

The proposal keeps a lease owner, an epoch and an expiry for the session. Give the desktop epoch seven. After the phone takes over, give it epoch eight. A write carries its lease information and epoch so the server can check current authority before passing an action to the executor. The delayed desktop approval belongs to epoch seven even if it arrives a millisecond after the new lease began.

![Lease generation and event replay during a device handoff](./assets/diagram-1.png)

## Three identifiers answer three different questions

An epoch tells the server which generation issued a write. An event sequence tells a reconnecting viewer how far it has read. An idempotency key lets the server recognize another delivery of the same action. Replaying all missed events on the desktop can bring its screen up to date. That replay gives the desktop no new lease. Conversely, an action from the current lease could still arrive twice and needs deduplication.

Set up two simulated devices and hold back the epoch-seven approval. Grant epoch eight, release the delayed request, then submit the phone's approval twice with the same idempotency key. Record each server decision and count the actions that reached the executor. Expect the stale approval to have no effect and the phone's two deliveries to cause one action. Finally, disconnect the phone, let its lease expire, and test a new application for control. These are prospective acceptance checks for handoff and recovery. A screen that says “You have control” verifies only what the interface displayed.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
