# Why a contact can still see you after you remove them

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why a contact can still see you after you remove them](./assets/cover-16x9.jpg)

Alice removes Ben from her contacts, then changes her mind. She adds him again and no approval request appears on his phone. In another test the same button does produce a request. Before debugging delivery, read the two directional contact records. They explain both outcomes and tell you whether a notification should exist at all.

## A pair of contacts has two histories

When both people are friends, Alice has an outgoing relationship to Ben and Ben has one to Alice. Removing Ben marks Alice's outgoing record as deleted. Its identifier survives. The service also invalidates related cache entries for both users so each can read up-to-date state. Ben's outgoing friendship can remain effective. Reopen each person's contact list to see the result. Ben disappears from Alice's list while Alice can remain on his.

The difference matters when Alice adds Ben again. The documented recovery branch requires that her deleted record previously represented a friendship and that Ben's reverse friendship is still valid. The service restores her old relationship identifier. It skips approval and sends no new friend-request notification. Record identity is useful evidence here because a newly created relationship could look identical in the contact list.

![Decision path for restoring a removed contact](./assets/diagram-1.png)

## Change just the reverse edge

Reset the fixture to two current friends. Have both people remove each other, then have Alice add Ben using the same channel as before. A missing or deleted reverse relationship sends the operation through the current application and channel rules. A channel requiring approval should produce an application. Before approving, check it still exists in pending state and has yet to expire. A channel allowing a direct add can proceed according to that policy.

For a regression test, save the two relationship IDs before each run. Compare the two lists after deletion, then capture the outgoing ID, application status and notification record after re-addition. Repeat the mutual-deletion case once with approval enabled and once with a direct-add channel. Keep blocking in a separate fixture because it represents a different relationship state. When a user reports a missing notification, these observations establish whether a delivery investigation is needed in the first place.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
