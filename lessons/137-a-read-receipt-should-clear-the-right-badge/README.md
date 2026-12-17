# A read receipt should clear the right badge on the right device

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A read receipt should clear the right badge on the right device](./assets/cover-16x9.jpg)

On a phone, a member reads part of channel A. On the same member's laptop, channel A still shows the old count, while the badge for channel B disappears. A generic “clear unread” signal cannot say whose reading position changed, where it changed or how far it advanced. Those details are necessary even when both devices are connected.

## Store a reading position for each account and channel

AstroIM's markRead checks membership and channel read permission. It clamps the reported position to the available latest sequence and uses GREATEST to advance the stored read position. A delayed report cannot move an already confirmed position backwards. An empty request or a nonpositive reported sequence means mark through the current latest position, so use an explicit positive sequence to exercise a partial read.

Consider a fixture with twelve messages in A and a mention at sequence 11. Leave another unread message in B. Mark A through 10 on the phone. A still has two unread messages and the mention remains outstanding. Replay a report of 7 and the stored position stays at 10. Advance to 12 and the covered mention and unread count can both clear. None of those steps touches B.

![Account-scoped channel read positions, live notification and summary recovery](./assets/diagram-1.png)

## Recover when the laptop misses the event

The service sends a channel read notification to the user's own online endpoints after persistence succeeds. Delivery failure leaves the stored progress intact. A receiving client verifies that the subject matches its signed-in account and updates only the specified channel. On reconnect it can read the community channel unread summary to recover progress even if no live notification arrived.

ChannelUnreadSummary and ChannelUnreadEvent carry latest_seq and read_seq, giving a device both the current channel position and the user's progress. Old clients ignore the additional fields. New clients decoding older messages see zero for both. Overwriting a confirmed position of 10 with that default would recreate the very backwards jump the database update prevents.

For an acceptance run, capture the summary and badges on both devices after the partial read and the delayed report. Disconnect the laptop before marking the remaining messages, reconnect it and fetch the summary. Include each SDK version alongside the final values for A and B. The protocol defines monotonic persistence and recovery. The visible results for a specific pair of client versions need that separate cross-device check.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
