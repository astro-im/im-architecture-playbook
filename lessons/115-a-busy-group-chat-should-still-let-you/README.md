# A busy group chat should still let you reach the Report button

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A busy group chat should still let you reach the Report button](./assets/cover-16x9.jpg)

A public chat with 5,000 members receives 50 messages in one second. If each message is delivered to every member, the service faces up to 250,000 recipient deliveries for that second. That figure assumes one delivery per recipient for every message. A production throughput measurement would also need the actual number of connected recipients. On a phone the same second may schedule 50 separate list updates while someone is trying to open the group menu.

## Bound the work before publishing

At ingress, validate text length in bytes and constrain the shape of rich cards. Group-wide mentions deserve a server-side role check because a single mention can generate work for the entire membership. Test ordinary multilingual text, emoji, accessible labels and administrator announcements against the chosen rules. Good limits keep those messages usable on the least capable supported client.

Three different observations help a moderator decide what to do next. A per-member, per-group window can slow one speaker without affecting their private conversation. A group-wide water mark can enable slow mode and notify the administrator. Finally, similarities across recent messages can flag repetition even when the group as a whole stays within its budget. Identical replies to an event announcement are common, so a cluster of matches also needs context.

![Group chat safeguards from ingress to rendering](./assets/diagram-1.png)

## Define what reaches the timeline

For messages subject to a scoped shadowban, the proposed isolation route keeps the entry out of shared history. A sender-side acknowledgement can coexist with an unchanged group sequence number. No recipient fanout or offline notification should be scheduled. The moderation record belongs in a separate access-controlled audit trail. Give reviewers the group, reason and expiry so they can lift an incorrect restriction and distinguish it from slow mode.

## Measure responsiveness at the receiving end

Try an ordinary burst during a test event. The sample client design batches list refreshes over 150–200 milliseconds and initially displays up to 500 characters of a long message. Verify that expanding the message works and that the group menu and reporting flow stay responsive during the burst. For the isolation check, compare the sender, an online member, and another member who reconnects afterward. The last device tests the history path even when live delivery and push both appear quiet.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
