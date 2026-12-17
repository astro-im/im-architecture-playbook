# Why Deleting a Conversation Needs Its Own Sync Cursor

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why Deleting a Conversation Needs Its Own Sync Cursor](./assets-en/cover-16x9.jpg)

Alice's phone removes a conversation from her list while her laptop is offline. No one sends a message. When the laptop reconnects, its newest message sequence is still correct, yet the conversation should disappear from its sidebar. The missing piece is a record of the change to Alice's list.

## Put each cursor on its own record

A message position orders content within one conversation. It lets a reader resume pulling messages for that conversation. A list sync position orders changes to the conversations belonging to one application and user. Pinning a row, updating a preview or removing a conversation can therefore advance Alice's list position without inserting a synthetic message into chat history. Bob has his own row for the same conversation and his own list position.

In AstroIM's list design, Redis helps allocate the sequence and can align with existing PostgreSQL state during initialization or recovery. The assigned `sync_seq` is stored on the conversation row. A device with an existing list requests rows for its user whose positions are greater than its saved cursor, ordered by position. An allocated number can go unused if its write fails. The greater-than query still reaches later successful updates.

![Message sequence, per-user list sequence and the device checkpoint](./assets-en/diagram-1.png)

## Synchronize a delete followed by a restore

Start Alice's laptop at list cursor 20. Her phone soft-deletes the row at 21 and restores the same row at 22. If the laptop pulls between the two operations, the incremental response includes the deleted row. The laptop can remove its cached item and restore it on the next pull. A new device taking its first snapshot sees active rows only. It has no previous copy to remove.

If the laptop waits until both operations finish, the server may return only the active row at 22. The query reads the current version of each qualifying row, so an offline device can reach the correct final list without observing every intermediate operation.

To verify progress, stop the laptop before it persists a returned batch. On restart it should be able to reapply that batch and then save the next cursor. Compare Alice's result with Bob's unchanged list. A separate authorized history query answers whether Alice can still read old messages. A list deletion alone describes what belongs in her sidebar.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
