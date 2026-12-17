# How a moderation recall reaches the phone that was offline

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![How a moderation recall reaches the phone that was offline](./assets/cover-16x9.jpg)

A moderator recalls a photo while one recipient has chat open and another has put their phone in airplane mode. The online copy disappears. A week later the second recipient opens the app. What tells that phone to clear a photo it already downloaded? A recall needs the same durable ordering and catch-up mechanism as the conversation itself.

## Decide when a message becomes visible

The proposed send path runs a small local check before publishing. It normalizes text for matching against high-confidence rules and checks media signatures against known items. More expensive work, such as checking surrounding messages, reading text from an image, or transcribing audio, goes to an asynchronous review queue. The example design budgets under 30 milliseconds for the synchronous stage and one to five seconds for deeper review. Those numbers are design targets. Actual timing needs measurements of both processing time and queue delay.

For a room using post-publication review, recipients may have seen a message by the time a decision arrives. A higher-risk public room can hold a message until review completes. This choice changes what happens during a reviewer outage. A held item needs a visible pending state and a path to resume processing.

![Moderation review and durable recall across connected and offline devices](./assets/diagram-1.png)

## Put the correction in the conversation

On recall, the server marks the target message recalled, clears its served content and removes affected media and cached copies it controls. Any evidence retained for review belongs in restricted audit storage. Append a durable system event, `CMD_FORCE_RECALL`, with the target ID and a new conversation sequence number. Push the event to connected clients. Devices resuming from an older sequence will encounter it through normal incremental sync.

A client consuming the event clears the local message body, removes cached media and refreshes the conversation-list preview. It can also try to cancel a pending system notification where the platform supports that operation. Previously seen content lies outside what a recall can retract.

## Test the cached copy

Deliver a harmless photo to two test devices and open it on both. Disconnect one, recall the message, and inspect the online device and the server's history response. Reconnect the second device and wait for its sync cursor to pass the recall. Inspect the chat row, thumbnail and list preview separately. Repeat the sync once more. A replay should leave the same placeholder in place.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
