# Why does another chat's traffic slow down my typing?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why does another chat's traffic slow down my typing?](./assets/cover-16x9.jpg)

Open group A, scroll halfway through yesterday's conversation and start typing. Now send a burst of messages to group B from a second client. B's sidebar preview and unread badge should change. Your draft and scroll position in A should survive. This small experiment can distinguish a slow write from a view that redraws far more than the write requires.

**TL;DR** A write to group B has two costs worth measuring independently. Time the SDK's commit and the UI work it triggers while someone is typing in group A.

## Give the list an owner that survives navigation

In AstroIM's Web and Flutter page design, the signed-in application shell holds the rows used to display conversations and contacts. Changing routes can dispose of a particular view while leaving those rows available. On return, the view can paint what the shell already holds. When it has no rows loaded, the adapter queries the SDK's local snapshot. An empty result from that query is a meaningful time to display an empty state.

Try that sequence offline. A connection banner can say that the client is reconnecting while yesterday's messages remain readable. If the list stays behind a spinner until the handshake succeeds, measure which dependency ties local rendering to the network.

![Cached rows and incremental updates during reconnect](./assets/diagram-1.png)

## Count the work per committed change

When the SDK commits a transaction for B, its notification can update B's row by stable identity. Log the affected row and the visible items rebuilt in A. Also record whether the input retains focus and the same message remains under the scroll anchor. A connection-state transition should have a small audience, typically a banner or status dot.

On Web, inspect effects whose dependencies cause the list to clear or resubscribe. On Flutter, check whether moving between kept-alive tabs tears down a subscription. A virtualized list can have few visible widgets and still spend time sorting its entire data set for each message.

## Measure what the user waits for

Time the interval from local commit to notification and from notification to row paint. Measure keystroke-to-character latency alongside both. Time the first readable cached row on a repeat visit. Repeat on a fresh installation to observe the skeleton giving way to an empty result. A burst of 50 messages per second is a workload to try. Publish the device, number of conversations and measurements alongside any throughput claim. The architecture describes the intended update path. Only a run against a specific screen shows how much work it actually does.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
