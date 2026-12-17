# A two-account smoke test for the first real chat message

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A two-account smoke test for the first real chat message](./assets/cover-16x9.jpg)

A message bubble appears on the sender's phone. The recipient has an empty chat. Both observations can be accurate. The sender may have rendered a local row before any peer received the message. The first integration test should tell the next engineer exactly how far that particular message travelled.

**TL;DR** Use one test message to connect four observations across two clients, from the sender's submission through the recipient's read receipt.

## Put the receiver in position first

Use two separate test accounts, Alice and Bob, that are already contacts. That keeps message requests and inbox filtering out of this particular test. With the AstroIM JavaScript SDK, subscribe Bob to `MESSAGE/receive` and Alice to `MESSAGE/read.ack` before connecting. Register connection and error observers as well. Log in and wait until both clients are online at the application level.

Send a plain text message with a unique marker for this run. In `sendTextMessage`, `to` takes Bob's user ID. Keep the conversation ID available for operations scoped to the conversation. Both identifiers can look like arbitrary strings. Substituting one for the other changes which entity the SDK is addressing.

![The first direct message from send to read receipt](./assets/diagram-1.png)

## Follow the same record across four observations

| Observation | Evidence to retain |
| --- | --- |
| Alice sends | The run marker, the returned message identifier and Alice's connection state |
| Bob receives | A matching message in Bob's receive event |
| Bob reopens the chat | The same record in the SDK's conversation query |
| Alice observes a read | A receipt for this conversation covering the visible sequence |

On Bob's side, close the conversation and reopen it with `openConversation`. This exercises local rereading after the event has passed. Mark the largest visible sequence as read using the conversation ID. Alice's receipt completes the round trip. If Bob receives the event but cannot reread the row, check the local commit and the scope of the query. Reopening a page should also leave just one active subscription.

## Extend the test one claim at a time

A cached reread says little about history roaming. To test that path, start a clean instance that lacks the row and wait for synchronization. To exercise pagination, seed more history than fits on the initial page and call `loadOlder`. At teardown, unsubscribe and dispose of the test clients. Retain redacted identifiers and stage results. A passing run establishes this account pair, platform and direct-message path. Other bindings can reuse the observations with their own API names.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
