# A three-item unread summary needs a source for every decision

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A three-item unread summary needs a source for every decision](./assets-en/cover-16x9.jpg)

“Can we ship on Friday?” appears early in a long release discussion. Several hours later the release owner writes, “Move it to next week.” A colleague coming back to hundreds of unread messages sees a summary saying “Friday release.” The sentence is short, grammatical and built from words that people actually used. It is also the wrong decision.

AstroIM's unread-summary proposal makes the source of a decision part of the output. It is a product design awaiting implementation and validation. The release conversation is a way to specify what a correct result would look like before choosing a model or a scoring system.

## Freeze the unread interval

When a reader asks for a summary, identify the user, conversation and unread range for this request. Classify the visible evidence within that range. A question, a guess, a decision, an assigned task and a direct mention can each matter to the reader, but they carry different commitments. A summary item could consist of its type, a short description and the message identifier that supports it.

In the release example, the decision points to the owner's later message. The earlier question can supply context if needed. A layout with three slots should happily display one decision. A conversation containing only small talk can yield zero decisions. Filling empty slots by turning suggestions into commitments makes the summary less reliable with every added line.

![Unread summary entries linked to the messages that support them](./assets-en/diagram-1.png)

## Test what happens when the evidence disappears

Ask someone who missed the discussion to read the item, open its source and repeat the final arrangement. Record whether an error concerned the fact, its author or the order of events. Now withdraw the deciding message, or remove this reader's access to it. Revisit both the summary and the source. Disabling the link while leaving “Move it to next week” in the preview still discloses the withdrawn content. The visible item itself must reflect the new state.

A cached summary poses the same problem if the reader can no longer decrypt the underlying material. Check visibility when displaying the digest and again when resolving its source. Those are two distinct opportunities for access to have changed. A meaningful acceptance result would establish that the reader found the right decision while entitled to it, then lost access to its substance through both surfaces when that entitlement changed.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
