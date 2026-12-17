# Paging backward when every visible message is still pending

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Paging backward when every visible message is still pending](./assets/cover-16x9.jpg)

Imagine a chat with room for three messages on its newest page. While offline, you tap Send three times. When you reopen the chat, all three bubbles are there, waiting for a server sequence. You scroll up to read the earlier discussion. Taking the smallest sequence on screen now produces no value, even though the server holds messages 38, 39 and 40.

![How pending sends share the newest page with sequence-based history](./assets/diagram-1.png)

## Selecting a page and displaying it are different operations

AstroIM's conversation orchestration guide gives unconfirmed pending or failed items priority for *inclusion* in the newest page. Fill spare capacity with confirmed messages. Once the rows are selected, display confirmed messages in ascending server sequence, then display pending items in their local creation order. This preserves continuity while someone waits to find out whether their send succeeded. Truncating an already sorted array from the wrong end can silently discard the very bubbles the user came back to check.

An older page uses positive server sequences. When even one confirmed message is visible, its sequence can participate in finding the smallest valid bound. When all three slots are pending, leave `hasMore` true and call `loadOlder(id, 0, 3)`. In this API, zero requests the newest batch of confirmed history. The returned 38, 39 and 40 give the following call a real boundary of 38. Every sequence in that next page should be positive and strictly below 38. Pending rows belong to the newest page and should never reappear in those earlier pages.

## An acknowledgment arrives in the middle of the fetch

Let the first pending send receive sequence 41 as the request for older history completes. Correlate the acknowledgment with the existing bubble using the SDK's send nonce. It can now take its place among confirmed messages. Appending a second bubble would display the same send twice. Changing the paging boundary to 41 would also revisit history the user has just fetched.

Repeat this interleaving, reopen the chat and count the messages by send identity. Verify the first older request used zero and the following request used 38. The guide documents this selection policy and records Native adoption. Checking those requests and identities on the integrating application's version is what establishes its actual behavior.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
