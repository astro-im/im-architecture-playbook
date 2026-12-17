# Three kinds of update can arrive on the same chat connection

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Three kinds of update can arrive on the same chat connection](./assets-en/cover-16x9.jpg)

A desktop app queries a contact's status. A moment later the contact comes online, and the same user's phone sends a chat message that needs to appear on the desktop. Three inbound publications can arrive close together. One belongs to a pending query, one changes a contact badge and one updates message history. Counting publications tells you little about whether any of the three reached the right destination.

## A presence subscription is an application operation

The JS client can express interest in a contact with a `presence/subscribe` command and a Protobuf request body. The service applies its business checks and records the subscription. The command's reply can establish that registration succeeded. A later status change arrives as a separate event for the registered listener. A one-time query has its own correlation ID and should settle the caller that requested the current state.

This distinction matters at startup. A screen that receives the first query result can display a valid status and still fail to show any subsequent change if its subscription never took effect. Observe the subscription outcome, the query reply and the event callback individually.

![Presence subscriptions, query replies and device synchronization over a shared connection](./assets-en/diagram-1.png)

## Select the device before selecting the callback

A message sent from the user's phone belongs to another delivery decision. The service chooses eligible sessions for the same account and can exclude the originating channel under its device-sync rule. The desktop receives the synchronization event over its existing connection. The event's type and fields route it into message handling. The contact whose presence the desktop follows has no role in selecting the destination for this message.

On a deployment with multiple gateway nodes, look for the selected device and node in the routing record. Seeing that a gateway wrote some bytes does not establish that the desktop received a sync copy or that the phone avoided a redundant echo.

## Make the three events interleave

Use two devices for one test account and a separate contact. Subscribe on the desktop, issue a query there and send a message on the phone. Change the contact's presence while the query is pending. Verify the query settles once, the presence listener receives its own update and the desktop history contains the phone's message with the expected ID. Then unsubscribe and repeat the status change, allowing for any events already in flight. Check subscription restoration separately after reconnect according to that SDK version's contract.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
