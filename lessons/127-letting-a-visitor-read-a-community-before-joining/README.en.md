# Letting a visitor read a community before joining

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Letting a visitor read a community before joining](./assets-en/cover-16x9.jpg)

A developer finds a public community and wants to know whether people still answer questions there. Reading yesterday's discussion is enough to make a decision. Silently adding that person to the member list would change a fact that matters to everyone else, including the people who approve new members.

## Define the reader before opening history

Here a visitor is signed in and has yet to join the community. AstroIM's preview exposes basic information about a public community and history from its public text channels. A pending membership application keeps the same reading scope. A private community is outside that scope, as are private channels within a public community. Even their titles can disclose topics that members intended to keep private.

The server decides which directory entries and messages it can return. Sending a message, entering a voice room and managing members each require their own membership and permission checks. Hiding the composer lets the visitor know what the page supports. The service handling a send request still has to make the decision.

![Public text-history preview and the membership application flow](./assets-en/diagram-1.png)

## Walk through one application

Start on the discovery page with a signed-in test account. Open a preview, read one conversation and inspect the community's member list from a second account. Browsing should leave the list intact. Cancel the join confirmation and check that the client issued no application. Then submit an application, revisit the page while it is pending, and repeat the history and voice-room checks. A failed application should leave the reader on the page. After approval, evaluate posting again using the member's actual role and channel settings.

A public read path also has a cost. Seed a demonstration channel with ten pages of public history, request the pages in order and record bytes, latency and request count. Repeat with an empty channel using the same page size. An empty successful result and a refusal to read need different UI states. Bounded pages and selecting only the fields needed for preview give the experiment a clear starting point.

Code review covered the client and service changes. A later web integration check recorded a real account opening the read-only preview. Full browser and mobile state coverage remains open. The ten-page exercise is a way to choose and evaluate a rate limit, including legitimate readers it would reject. The available checks supply neither a production threshold nor a measured abuse-prevention result.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
