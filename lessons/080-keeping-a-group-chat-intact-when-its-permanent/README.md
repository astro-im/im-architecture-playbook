# Keeping a group chat intact when its permanent ID arrives

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Keeping a group chat intact when its permanent ID arrives](./assets/cover-16x9.jpg)

Open a group and request an older page while its provisional conversation row is still on screen. The server supplies the permanent identity before the page returns. If the history callback writes to the row it captured when it started, the sidebar can end up with two entries for one group. Rename the temporary row and the race still exists in the callback.

![Routing late history responses to the permanent group conversation](./assets/diagram-1.png)

## Resolve ownership at write time

The SDK can make a provisional row available immediately and keep a mapping to the canonical conversation once the server identifies it. The conversation type is an explicit field. Outgoing group messages use the group target. Guessing the send route from an ID prefix lets a formatting detail decide whether a message goes down the direct or group path.

During the transition, associate the pending sends, stored history, unread state and preferences with the resolved row. A pin or mute setting should still belong to the same conversation. History callbacks and send acknowledgments already in flight need to resolve the mapping before they update storage. The same write must respect the account it belongs to. If someone has switched accounts during the request, the result has no business updating the newly opened account's list.

## Two different titles can identify the same group

An explicit group name comes from group metadata. For an unnamed group, the server derives a stable title from each member's perspective and syncs it in that member's conversation row. Suppose Ada, Ben and Cam have distinct group nicknames. Ada could see “Ben, Cam” while Ben sees “Ada, Cam.” Both send to the same group target. Recomputing an automatic title after a membership change should advance the affected list sync. An explicit name retains precedence.

Hold an older-history response until after the ID transition, then release it. Check the row count, destination type and unread state separately. Reopen the unnamed group as two members, change one nickname, and compare each resulting title with the one the server supplied for that viewer. Recording both users' titles catches errors that a single screenshot cannot reveal.

The identity and naming changes are recorded on development branches. The two-account exercise is an acceptance procedure that still needs to run against a real deployment.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
