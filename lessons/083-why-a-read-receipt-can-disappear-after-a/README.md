# Why a read receipt can disappear after a recall

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why a read receipt can disappear after a recall](./assets/cover-16x9.jpg)

In a two-account web test, a sender recalled a message the recipient had already read. The original text disappeared as expected. Then the sender refreshed. The recall placeholder was still there, but the double check mark was gone. A tester watching the live exchange would have missed the failure entirely.

![Following a read receipt and a recalled message through a fresh storage read](./assets/diagram-1.png)

## What the two marks tell the sender

A read receipt provides evidence that the peer acknowledged reading through a position in the conversation. Recall changes which content should be visible at the original message ID. Recalling a message cannot undo someone's earlier reading of it. Storing both facts in a single status value makes it easy for the later write to erase the earlier evidence. The symptom appears when the client rebuilds the view from storage.

Merge the recall marker and the effective receipt independently. Rendering the recalled content should yield one placeholder at the original position. If the client already has valid read evidence, it can display that alongside the placeholder. For a legacy cached message, an intact recall protocol marker can restore the recalled presentation. If the receipt evidence has been lost, the client has no basis for manufacturing a read mark from that marker alone.

## Write down which account refreshes

In a direct conversation, have Alice send a test message and let Bob read it. Check that the receipt reaches Alice before she recalls the message. Refresh Alice's client, find the original server ID, and check both the recalled flag and the surviving read status. Recording that precondition distinguishes a lost receipt from a receipt that never arrived.

The group check has a different observer. Refresh the recipient and find the original ID in that member's group conversation. There should be one placeholder with no old body. A missing target row in a group test and an old body resurfacing in an in-memory replay point to different defects. Counting placeholders alone would hide which read path failed.

The web record covers two accounts connected to a live IM service, including a fresh read after recall. Native work in this round used replay and code inspection for direct-chat state and group conversation assignment. Flutter presentation and physical-device behavior require their own evidence. Document the account, message ID, chat type and read path with the result so a passing web check keeps its proper scope.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
