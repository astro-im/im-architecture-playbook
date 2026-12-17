# The push registration left behind after an account switch

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The push registration left behind after an account switch](./assets-en/cover-16x9.jpg)

A work phone switches from account A to account B. A message for A arrives on the lock screen. There are two plausible explanations before anyone opens a log. The notification may have been in the tray since before sign-out, or the push service may still consider this phone eligible for new messages addressed to A. The second problem can survive a perfectly successful registration for B.

## Put both accounts on paper

The push registration table uses the application, user and device as its unique key. Token, platform and enabled state belong to that row. Assume that a handset called Birch and a spare phone called Pine both start under A. Registering Birch under B writes the key for B and Birch. It cannot conflict with the key for A and Birch, even when the provider token is identical. That token addresses an installation and may change after a reinstall. The current authenticated account supplies the user identity for the binding.

![Account switch on one test phone, with a second phone retaining its original registration](./assets-en/diagram-1.png)

Registration and update share a write operation. The corresponding removal targets one application, one user and one device. On sign-out, remove or disable A's association with Birch. Keep Pine eligible for A. After B signs in, register Birch under B. If a timeout prompts a retry, associate it with the sign-in session that originated the work. Consider a rapid A-to-B-to-A switch. A delayed sign-out from the first A session could arrive after the second A session legitimately registered Birch again. A database conflict key alone cannot tell those sessions apart.

## Trace a switch on an unreliable connection

Delay Birch's sign-out request and complete B's login before allowing the old response through. Once the network recovers, query eligible devices for both users. With only these two phones in the fixture, the expected sets are A with Pine and B with Birch. Follow up by signing back into A and replaying a delayed request from its first session. This exercises whether requests can change ownership after their original session has ended.

Leave one harmless old notification in the tray during the switch. Give each subsequent test message a distinct ID and record when it was sent. Tap the old notification while B is active and check authorization for the destination conversation. The registration code establishes how the server selects a device. Client ordering, a provider accepting a new send and the phone actually showing that send each need their own evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
