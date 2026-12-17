# A chat client received message 103. Where are 101 and 102?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A chat client received message 103. Where are 101 and 102?](./assets/cover-16x9.jpg)

A phone has messages 1 through 100 on disk. Its connection drops. When it reconnects, the first live message it receives is 103. The message belongs in the chat immediately. But if the client saves 103 as its history cursor, the next request for “everything after 103” will skip 101 and 102. The client can stay connected for the rest of the day and still show an incomplete conversation.

The fix starts with two different questions. What is the highest sequence number the client has seen? Through which sequence number can it actually account for the conversation history?

## A cursor is a claim about what is on disk

Keep a per-conversation cursor for the contiguous, persisted history. In the example, store 103 under its normal message key and leave the cursor at 100. Request the missing range. If only 101 arrives, the cursor can move to 101. Once 102 is stored, the copy of 103 already on disk becomes part of the same contiguous run, so the cursor can advance to 103 without fetching 103 again.

This is also a useful crash test. Stop the client between a page of history arriving and the local write completing. After restart, a cursor that still points to 100 costs a redundant fetch. A cursor of 103 with only 100 messages on disk costs two messages that normal incremental sync will never request. Make overlapping writes idempotent and advance the cursor against durable local state.

![How a reconnecting chat client handles a gap in message history](./assets/diagram-1.png)

## Give a small gap and a large backlog different read paths

On reconnect, fetch the lightweight conversation snapshot first. It tells the client the server's latest sequence for each conversation. For a short gap, page forward from the contiguous cursor. The example policy uses a gap threshold of 200 and reads 50 messages per request. Both numbers are tuning choices. A phone resuming after a train journey and a tablet waking after a month have different work to do.

For a large backlog, fetch the newest page first so the conversation opens on recent activity. Persist the still-missing interval between the old cursor and the beginning of that page. Older messages can then load with a backwards cursor as the reader scrolls. Fetching the tail improves time to first useful screen. It does not fill the interval behind it.

## Check that recovery can finish

Open the conversation with the 100, 103 pattern and deliver the missing records out of order. Check the stored cursor after each write. Then exercise a range the server says has no more retrievable records. The response needs an unambiguous end condition or a documented next valid sequence. Otherwise the client can keep asking for the same gap. On foreground resume, prioritize the chat the user opened and batch other active conversations so one reconnect does not trigger a history scan of every quiet group.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-04-a-chat-client-received-message-103-where-are-101-and-102-2424) · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
