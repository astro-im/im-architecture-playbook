# Why does the assistant call itself the librarian in only one channel?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why does the assistant call itself the librarian in only one channel?](./assets/cover-16x9.jpg)

The book club wants its assistant to introduce itself as the librarian. The events channel wants the same assistant to keep its usual introduction. Someone updates one example dialogue. When the next generated response sounds odd, calling the model ten more times is an expensive way to discover which configuration actually reached it.

## Resolve one request on paper

AstroIM assembles the persona starting with built-in defaults, then applies the application, community and channel layers in that order. The scope comes from the request as resolved by the server. A field supplied by a client should never give it authority to select another channel's persona. Two channels can share a community glossary while supplying quite different examples of how to greet a newcomer.

Give each layer something recognizable. Put the general form of address in the application settings. Add “reading circle” to the community glossary, alongside a prohibited expression. At the book-channel level, provide a sample exchange that uses “librarian” and repeat the prohibited expression. Leave the events channel's examples empty. Now a snapshot of the resolved configuration can answer where each piece of the prompt came from.

![How four configuration layers contribute to a channel persona](./assets/diagram-1.png)

## Each field has its own inheritance rule

Prohibited expressions accumulate with duplicates removed. Glossary entries from a parent layer can carry into a child. A nonempty dialogue example set at a more specific layer replaces the earlier examples. This last rule lets the book club teach its introduction without also feeding the model an older, conflicting exchange. Replacing the entire persona would lose the glossary. Appending every list would keep both introductions.

Inspect the resolved book-channel configuration. It should contain the community term, one copy of the repeated prohibition and the book club's example. Compare the events channel to its earlier snapshot. Next, clear the book club's example set. The inherited dialogue should become visible there again.

This gives you a diagnostic sequence that works even when the model varies its wording. Check the request's scope, compare the stored settings, inspect the resolved fields, then look at what went into the model request. If the assembled prompts agree on the expected form of address, evaluate style adherence using actual responses. A passing merge test establishes field inheritance. Whether a reader recognizes the librarian's voice is a separate question.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
