# A friend request takes two routes through a chat client

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A friend request takes two routes through a chat client](./assets/cover-16x9.jpg)

A phone reconnects after a friend request arrived. The bell shows a new item. The contacts screen still says there are no pending requests. Both screens can be behaving exactly as their event handlers specify. The problem appears when a client implements only one of the two reads needed to recover after a disconnect.

## What the bell can recover

AstroIM's downlink specification assigns system notifications to L1. The APP service stores the notification before sending it to an online client via `APP/s_ntfs`. The live payload is a `NtfPush` envelope containing a `NtfItem`. The item names the domain and the action, such as a contact request arriving or being accepted. The envelope's `sync` field describes a change to the notification record, such as an update, read or deletion. Using that field as the contact action can give “mark as read” a meaning the sender never intended.

If the device misses the live envelope, it can fetch the same item via `APP/ntfs`. Merge on the notification event ID. Otherwise a perfectly ordinary sequence, receiving the live item and then refreshing the inbox, can put two rows under the bell. The category and business action travel in the notification payload so a consumer can interpret a stored item without the original MQTT transport metadata.

![A stored notification and a live contact event feed different screens](./assets/diagram-1.png)

## What the contacts screen needs

L2 lets a feature send a live event in its own vocabulary. In this case `CONTACT/s_friendRequest` carries a `Request` object. An open contacts screen can show the pending request immediately. After going offline, the screen asks the contacts service for its latest request list. A request could have been accepted on another device while this one was disconnected. Replaying an old event over that fresh list could bring back an action that has already been taken.

To test the distinction, disconnect the receiving account, send it one request and reconnect. Capture the notification event ID from the inbox fetch and the request ID from the contacts query. Expect one stored alert and one pending request. Mark the alert read and fetch the request again. It should remain pending until someone acts on it. Then deliver a live notification followed by its fetched copy and check that they merge. These are acceptance checks for a client integration. The protocol specifies both recovery reads, while each client still needs to demonstrate that it performs them.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
