# Which message owns a late translation?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Which message owns a late translation?](./assets/cover-16x9.jpg)

A colleague writes “周五冻结版本” in the release channel. I want to read “Freeze the release on Friday.” The teammate beside me wants the original Chinese. We can both be looking at the same message while asking the client to display different text. A translation toggle on the sender's device cannot express those two preferences.

## Decide whose words enter history

AstroIM's translation design distinguishes translation before sending from translation while reading. Before sending, the author needs to see the wording they are about to submit. The product also needs an explicit choice about what enters history. A reader switching their display language later should never appear to have edited the author's message.

On the receiving side, use the applicable global or conversation preference and check permission before selecting a provider. Message delivery can finish while translation is still pending. The reader can see the Chinese announcement immediately, then an English rendition beneath it. If the request times out, leave the announcement visible and let the reader retry its translation.

![Associating a translation with its source message](./assets/diagram-1.png)

## The third row can change underneath a request

Suppose I request the English rendition and leave the release channel. A new message arrives, pushing the announcement down the list. When the reply from the provider arrives, the third row on my screen might now belong to a different conversation. Associate the response with the conversation and the stable message identifier captured when the request began. Check the requested language and source revision before presenting it. If someone has since edited “Friday” to “Thursday,” an otherwise excellent English translation is out of date.

Those same distinctions matter when reusing work. Caching by message ID alone lets the first English translation satisfy a subsequent request for Japanese. Including the language still leaves the edited-date case. A cache hit also needs to respect the reader's current access to the original.

## Rehearse the race with two readers

Give two readers different language preferences and the same fictional announcement. Delay translation, change conversations, then return. Check the source text, the target language and the bubble receiving each result. Repeat with an edit during the delay, then with a provider timeout. Record delivery, translation completion and visible update separately. These are acceptance checks for the design. They tell an engineer which event went wrong without mistaking the provider's response time for message delivery latency.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
