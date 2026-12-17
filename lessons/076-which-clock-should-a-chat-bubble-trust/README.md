# Which clock should a chat bubble trust?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Which clock should a chat bubble trust?](./assets/cover-16x9.jpg)

Set a phone five minutes fast and send two messages. While the phone waits for an acknowledgment, a local timestamp gives each bubble a perfectly serviceable label. Now watch what happens when the server accepts the sends. The labels should change. If that correction also moves the boundary of the history page, the app has given one field two incompatible jobs.

![How a pending send acquires server time and a conversation sequence](./assets/diagram-1.png)

## Choosing a time to display

AstroIM's common write path records the time the message entered the server as `receive_time`. The send acknowledgment exposes that instant as `ingressTime`. The client can correlate the acknowledgment with the outgoing bubble and replace its provisional time. History and push delivery use the same meaning for the confirmed timestamp. Using the time a database write finished would mix storage delays into the time people see in their chat.

Keep the source of a value in mind when merging records. Suppose a fresh acknowledgment supplies a server time, then an older history record arrives without that field. Assigning the current device time as a default would undo the correction. Retain the confirmed value. An older message that has never acquired a server timestamp may still display a provisional one. Format the millisecond timestamp once in the viewer's time zone.

## Paging through the same two messages

Suppose the server assigns conversation sequences 71 and 72. Even if both messages reached it in the same millisecond, their positions are distinct. An earlier-history query can use 71 as its exclusive upper bound. Correcting a label on either bubble leaves that query unchanged.

On the web client, history scope determines whether opening a chat or paging back may fetch records. With local-only history selected, inspect the requests as you reopen the conversation. The browser should use what it already stores and continue receiving new messages. With all-device history enabled, it can show the local page first and fetch missing records. Switching scope should preserve the records already on disk.

Targeted JavaScript and Native regression tests cover timestamp precedence. A useful follow-up is to replay a cached record missing its timestamp after the clock-skew test and compare both the labels and the next history request. The public DTO still lacks a timestamp-source field, Native channel send and history lack public entry points, and the web scope switch still needs a signed-in walkthrough.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
