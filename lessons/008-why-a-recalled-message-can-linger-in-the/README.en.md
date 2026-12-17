# Why a Recalled Message Can Linger in the Inbox Preview

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why a Recalled Message Can Linger in the Inbox Preview](./assets-en/cover-16x9.jpg)

Alice recalls a message about where to meet. Bob sees the recall notice in the open chat. When he backs out, the inbox still shows the original words. Before refreshing the app, capture both views. Refreshing may rebuild the list and erase the best evidence of where its incremental update stopped.

## Find the change to the message

The messaging service can identify the affected body by conversation and server message ID. It checks whether the requester can recall that message, changes its visible state when the request succeeds, and produces the corresponding update. Record the conversation, the message ID, and the result. A client event for that same ID tells you which row changed in the open chat. You can make this correlation without copying the recalled text into logs.

## Follow the change to Bob's list

The conversation service owns Bob's preview, unread count, pinned state, and deletions from his list. Some of these values derive from message events. Others change when Bob acts on his own inbox. For example, pinning a conversation can move its row while leaving the last message untouched. AstroIM assigns conversation changes a user-scoped sequence called `sync_seq`. Use Bob's sequence to track his list even when Alice and Bob are looking at the same server message ID.

![A recall traced through its server message ID, conversation-list update, and an offline device's saved position.](./assets-en/diagram-1.png)

Inspect the affected conversation record in the updates returned to Bob. Did the server produce the revised preview? Which sequence and record type did it return? On the client, check the last applied sequence and inspect the cached row after the update. This separates an old preview already present in the response from a corrected preview that the device failed to display.

## Try the same recall with a second device offline

Leave Bob's phone disconnected during the recall. When it returns, let it request conversation changes from its saved position. Check that it applies the returned updates, including deletion markers where relevant, before inspecting the inbox again. A full login and a fresh list can conceal a faulty incremental path.

Specify the expected preview and unread count for the case you tested. Recalling the last visible message can affect the preview differently from recalling an earlier one. The intended unread change depends on product rules and read progress. The test passes when each device reaches the expected view from its own saved state.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
