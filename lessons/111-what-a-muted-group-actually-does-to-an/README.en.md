# What a muted group actually does to an offline push

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What a muted group actually does to an offline push](./assets-en/cover-16x9.jpg)

An engineer gets a bug report from a muted group. The conversation badge went up, a mention appeared, and the phone made a sound. Which assertion failed? Those observations come from different parts of a chat system. The most precise evidence about AstroIM's offline push policy comes from a test that never needs to make a phone ring.

## Read the side effects in the test

In `PushServiceImplDisturbTest`, an ordinary text message targets a recipient whose conversation is muted. The push service returns `CONVERSATION_DISTURBED`. The test also checks two calls that should never happen on this branch. Nobody looks up a device token and nobody creates a push record. Recording both absences matters because a service could return the expected status after accidentally scheduling some work.

For the mention case, the input is an `AT_MESSAGE` for a recipient who has already been selected. The fixture supplies a device registration. The service skips the ordinary conversation mute lookup and writes a local push record. This test would still pass if a separate component chose the wrong group members. It would also pass if a later provider call failed. The tested decision is whether this recipient's event proceeds to push preparation.

![Offline push preparation for ordinary messages and mentions in a muted group](./assets-en/diagram-1.png)

A third case makes the mute lookup fail. The policy continues toward device lookup. The fixture leaves that second operation unfinished and checks that the caller promptly receives an incomplete asynchronous result. That observation distinguishes a dependency error from a user's explicit mute setting. It also avoids making any claim about what the eventual device query will return.

## Translate the report into device checks

Use two members of a test group, Alice and Ben. Send an ordinary message, then a message that mentions only Alice. Ask each member to inspect the conversation unread count and their own mention list. Record the push service's decision for each intended recipient and, if a vendor request was made, its receipt. Then check the notification tray and repeat with the phone in silent mode, observing the banner and sound separately. Notification permissions and channel settings also affect what the phone does.

The unit tests cover the offline policy and the mention exception. A local success record alone cannot settle a report about cross-device unread counts or audible alerts. For the original bug report, the next evidence to collect depends on which observation the user expected to change when they muted the group.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
