# Updating a member directory when people keep joining and leaving

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Updating a member directory when people keep joining and leaving](./assets/cover-16x9.jpg)

An administrator scrolls a member directory sorted with online users first. One person joins, another leaves and a third receives a new role. A simple client could apply each event as a row edit. To get the new first page right, though, it would also need to know which row on the second page now belongs on the first, and how the server orders ties under the current filter.

## Use the event as a reason to read

AstroIM's integration contract groups membership changes for the same community within a 500 ms sliding window. It broadcasts a combined change notice to that community's online members. A receiver can deduplicate by event_id. The combined notice tells the client that the directory may be stale. Treating it as a complete list of individual edits would require details the contract does not promise to deliver.

A client with the relevant member page mounted uses a debounce of roughly one second, then requests the first page with the user's current filters. The service applies the current membership, sorting and filtering rules together. Combining changes at the sender cuts down notifications, while combining refreshes at the receiver avoids a series of competing reads. Subsequent pages still come from the normal pagination interface.

![Per-community event batching and a debounced first-page member refresh](./assets/diagram-1.png)

## Guard the response as well as the request

Suppose the user opens community A, receives a change and starts a refresh. Before it completes, they switch to community B. A late first page for A must never replace B's directory. Verify the community, filter and mounted page when applying the response. If the user is already elsewhere when the notice arrives, the client has no visible directory to refresh. Returning to A can use its ordinary loading path.

A useful fixture puts a join, a leave and a role assignment into one community's window. Deliver the same notification twice, add a notice for a different community and inspect the final first page against a fresh service read. Repeat with the client switching pages while the first read is in flight. Record the deduplication decision, number of fetches and final member order. A low fetch count alone would also be consistent with accidentally suppressing the last refresh.

The two timing values describe batching behavior. Network latency, service time and scheduling still affect when the reader sees the new roster. Measure those separately before making any claim about peak capacity or end-to-end freshness.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
