# A conversation comes back. How much history comes with it?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A conversation comes back. How much history comes with it?](./assets/cover-16x9.jpg)

Ada removes a direct chat after message 50. The next day Ben sends message 51 and his name appears in her sidebar again. She wants to read the new message. She also expects the chat to honor yesterday's deletion. Both expectations are compatible if the system remembers who removed the conversation and how far their deletion reached.

![A user's restored conversation row and the retained history deletion boundary](./assets/diagram-1.png)

## Restore the row for the person who removed it

Deleting a direct conversation soft-deletes the initiating user's conversation row. Ben has his own row, display name and visibility state. A deletion by Ada should leave his list alone. Her soft-deleted row can still participate in incremental list synchronization so her clients learn about its removal.

The next incoming message goes through the existing path that ensures a conversation exists. For Ada, that path should restore the original row, use the appropriate public display name for its title, and advance her conversation-list `sync_seq`. Creating a second logical conversation would split new activity from the original identity. Overwriting Ben's row would extend the scope of Ada's action to someone who never took it.

## Check the deletion boundary before storing history

Now delay a history response containing 49 and 50 until after 51 has arrived. If an SDK accepts that response just because the conversation is visible again, Ada's next refresh can bring back the messages she removed. The SDK should compare incoming message sequences with the retained deletion boundary before writing them locally. Both 49 and 50 fall within the deleted range. Message 51 is eligible. The equality case matters because sequence 50 was the last message covered by Ada's action.

Two counters participate in this example. The deletion boundary uses message sequences within this chat. The list sequence tells Ada's clients that a conversation row changed. Comparing an item of history with the list's `sync_seq` would make a decision about the wrong stream of events.

For acceptance, record both users' lists before deletion, after deletion and after the new send. Then release the delayed page and reopen Ada's client. Expect one restored row, the correct display name, message 51 and neither older message. Ben should retain his own conversation view throughout. The behavior and checks are specified on a development branch. Retrieving and comparing the results from two real accounts remains outstanding.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
