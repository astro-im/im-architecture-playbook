# Clearing a photo cache, deleting local history and recalling a message

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Clearing a photo cache, deleting local history and recalling a message](./assets/cover-16x9.jpg)

A photo arrives on both a phone and a tablet signed into the same account. The phone is running low on space. If the user clears its media cache, the photo bubble should still be there tomorrow. If they explicitly delete the phone's message history, reopening the chat should honor that decision. Recall has consequences for the other participants. Using the same confirmation text for all three actions leaves users guessing how far their choice will travel.

![The device media cache, the local history snapshot and server-side visibility](./assets/diagram-1.png)

## Follow one photo across two devices

Have a second test account send the photo and download it on both devices. Clear the phone's cache first. The files targeted by this operation are local copies of images, audio and attachments. Both devices should retain the message row. If the account still has permission to fetch the photo, opening the bubble again can download it to the phone. Check the unread count, pin and mute setting as well as the conversation entry.

Now delete message records on the phone. The confirmation needs to mention pending sends because removing unsent work can cost someone text they have no other way to retrieve. The local operation clears history, its related preview and unread state, while retaining the conversation, login, pin and mute settings. Ordinary synchronization should respect the local clearing boundary so the old photo row stays gone after refresh. The tablet should continue to see the history available to the account on the server.

## Give recall a fresh message

For the final step, let the authorized sender send a new message and recall it. Restart a receiving device. It should render the original message position as recalled and hide the body when it reads the updated state. This check concerns the visibility that the service can change across clients. A placeholder provides no evidence that every stored media copy has been physically destroyed.

Treat this sequence as a device acceptance test. Capture the message row, file availability, conversation preferences and preview at each step. A missing thumbnail alone is ambiguous until you know whether its underlying message survived. Include an account switch when checking local cleanup so you can tell whether deletion stayed within the selected account. The local-cleanup requirement still calls for physical-device verification of scope and account isolation.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
