# When a short cache page hides older messages

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![When a short cache page hides older messages](./assets/cover-16x9.jpg)

A user taps **Load earlier** in a chat that has weeks of history. The browser or phone returns two familiar messages and the scroll stops. Those two messages establish how much of the requested window survived in local storage. To know whether the user has reached the beginning, the client needs to know how that window was filled and what the history service actually returned.

![A partial local page, the exclusive sequence bound and the history fetch](./assets/diagram-1.png)

## Walk a single request through the cache

Consider a Native client in a mode that allows network history. It asks for 20 messages before sequence 100. Only sequences 95 and 96 match locally. A local snapshot is a good way to put existing content on screen promptly. The explicit request to scroll back still needs to be resolved. With a full local page the client can return it directly. For a short page, fetch against the requested sequence boundary using the identity appropriate to this chat.

A direct chat uses its canonical `conversation_id`. Group history uses the group's `target_id`. When a provisional ID has yet to resolve, expose that condition to the caller so it can wait or retry. Treating it as a successful empty query would leave the user at an imaginary beginning.

After a successful fetch, persist the returned messages, then reread the window before 100 using the original limit of 20. That read combines local and newly fetched data and applies the same boundary to both. Use the smallest valid sequence on the resulting page as the exclusive upper bound for the next request. Wall-clock corrections have no place in that calculation.

## What can the scroll control promise?

Turn off the network with those same two messages cached, then request the page again. The UI can keep showing them while offering a retry. A denial from the history service needs its own result. A server-enforced clearing boundary may legitimately limit the accessible history. A local clearing marker on its own cannot explain the outcome of an explicit network-enabled request.

For an acceptance run, capture the conversation or group identity, upper bound, page limit, response and persisted sequences. Repeat with the network unavailable and verify what the caller reports in each case. The Native integration notes describe gaps and acceptance criteria. Evidence for a particular app version requires running that build on a device and tracing the request through its local reread.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
