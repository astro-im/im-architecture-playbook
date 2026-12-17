# How to tell whether an encrypted session survived a restart

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![How to tell whether an encrypted session survived a restart](./assets/cover-16x9.jpg)

Two chat clients can exchange messages after a restart even if they silently created a new session. A stronger test leaves a reply in flight before one process exits. Its replacement must open that reply from the existing conversation. The next outgoing message must then be readable by a fresh process at the other end.

A device identity key identifies the endpoint. It cannot by itself reconstruct the current root key, sending and receiving chains, or message counters. The session record carries that progress. A test that checks only the identity fingerprint on launch can pass even when the next queued message is unreadable.

![Restore session state on both ends and check the next message](./assets/diagram-1.png)

## What the G2 restart run exercised

The AstroIM G2 exercise used a physical Android device, an iOS simulator, SDK bindings and files to exchange test envelopes. Android initiated a PQXDH session. The iOS test process opened the first ciphertext and generated a reply in the established session. The reply remained available while the Android process exited.

A fresh Android process restored the device identity, registration identifier, peer identity and session state. It decrypted the pending iOS reply and produced a follow-up. A new iOS test process loaded its own saved state and opened that follow-up. Process identifiers changed on both platforms. The restoration stages made no new prekey requests, and both iOS XCTest stages recorded successful assertions.

Those observations belong together. A new process identifier rules out simple reuse of the old process's memory. The delayed reply exercises state established before the restart. Successful decryption in the other direction checks the newly advanced chain, and the absence of a prekey request helps distinguish continuation from fresh setup.

## What would count as crash recovery?

G2 demonstrated orderly process restart in that fixture. Its transport was a file exchange. Extending the result to a shipping app requires the public SDK entry point, real message delivery, production secure storage and two physical devices.

For a separate failure test, keep the device identity but remove the test session record and check that recovery reports the missing state. Then interrupt a fixture before a chain update, after a write but before its acknowledgment, and after acknowledgment. Compare the ratchet position, saved message and pending retry at each boundary. The client must either recover a coherent committed state or report that it cannot continue. Record message identifiers and outcomes using disposable test accounts. That leaves enough evidence to diagnose a recovery result without retaining message bodies or keys in logs.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
