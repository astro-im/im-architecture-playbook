# An unread badge you can keep when you replace the UI

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![An unread badge you can keep when you replace the UI](./assets/cover-16x9.jpg)

A conversation's read cursor is 20 and its newest sequence number is 23. How many unread messages should its badge show? In the following AstroIM JavaScript SDK example, the answer is one. Subtracting the sequence numbers gives three, a plausible value that can go unnoticed until two different sidebars disagree.

**TL;DR** Keep one unread count per conversation in the SDK's projection. Both the sidebar and the application badge can then follow the same committed rows.

| Sequence | Record | Contribution to unread |
| --- | --- | --- |
| 21 | Text sent by the current user | 0 |
| 22 | Text received from the other user | 1 |
| 23 | Edit event | 0 |

Sequence numbers place records in order. A badge counts a subset of those records. The SDK looks past the read cursor for countable inbound messages represented in the message store. An edit may occupy a position in that stream without giving the recipient another message to read.

## Derive the badge from committed rows

The sidebar can get its initial rows from `listConversations` and read each row's `unreadCount`. It then consumes `conversation:updated`, replacing or removing the affected row. The application badge is the sum over current rows. A chat view may consume `MESSAGE/receive` to render a body. If the sidebar increments its own counter for every such event, it also inherits responsibility for filtering edits, recognizing the sender and handling replay.

![How per-conversation unread counts feed the application badge](./assets/diagram-1.png)

Suppose a second conversation already has two unread messages. The application total is now three. Another device reads through position 22 in the first conversation. Merge the new read position with the old by taking the larger value, then recalculate. The total falls to two. An older update carrying position 20 can arrive afterwards without reopening that message. When marking a conversation read locally, submit the visible sequence and let the committed update refresh the row.

## Run the fixture below the UI first

Drive this example with a controlled store, including the late cursor, replayed records and a new conversation represented only by a server summary. The JS implementation allows the server count to seed that last case while local message rows are absent. Run the same inputs through each sidebar, then remove the second conversation and check the total again. This separates a calculation error from a view that forgot to remove a row. A different SDK can use the same fixture to establish its behavior before promising parity.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
