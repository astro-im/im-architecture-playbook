# Draining a gateway without losing track of in-flight messages

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Draining a gateway without losing track of in-flight messages](./assets-en/cover-16x9.jpg)

A client sends a chat message just as its gateway asks it to move. The new gateway accepts the connection. Should the client send the message again? An open socket at the destination says nothing about whether the old gateway already handled the original request. Counting a handshake as a successful migration hides the most interesting part of the change.

## Decide which connections should move

The redirect decision starts with an authenticated connection. Compare its current entry point with the expected route and use the public endpoint rules to select a valid target. An unauthenticated socket or a connection with no usable destination cannot follow the same decision. Giving every socket an immediate reconnect instruction would turn ambiguous cases into additional load at precisely the wrong time.

A redirect conveys a reason, a destination and a suggested delay. Keep records for each stage under an anonymous test-session identifier. The source can tell you it sent the instruction. The destination can tell you that a handshake completed and that authentication succeeded. The application must still establish that the original conversation can send and receive again.

![Redirect, target handshake and application recovery across a gateway move](./assets-en/diagram-1.png)

## Follow a message across the handoff

Send one labeled test message before the move, one during the handoff and one after it. Compare the resulting messages by stable business identifier. If the middle request times out on the old path, resolve its outcome using that operation's retry and deduplication rules. Hold new business work until the session is ready. If the client spent time offline, compare its synchronization cursor with the recovered conversation history as well.

Run the first batch between two test entry points. Count redirects, completed handshakes, authenticated sessions and sessions that resumed traffic. Track clients that returned to the old endpoint or repeatedly alternated between the two. Repeat with the destination unavailable. An unresolved request should remain visible as pending or failed under the client's recovery policy.

Moving 100,000 connections is a capacity planning scenario. The redirect decision and its regression cases establish how the server describes a target. Size the next batch using observed handshake capacity, failures and time to resume messaging. A working redirect on two gateways gives no measured interruption time or safe batch size at that larger scale.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
