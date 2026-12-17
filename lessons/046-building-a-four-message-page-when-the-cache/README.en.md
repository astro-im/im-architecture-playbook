# Building a Four-Message Page When the Cache Starts at 104

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Building a Four-Message Page When the Cache Starts at 104](./assets-en/cover-16x9.jpg)

A client has processed sequence 100 and requests four more messages. Local memory contains 104 and 105. Redis supplies 102, 103 and 104. Between those layers the reader has seen five rows, yet it still lacks 101 and has seen 104 twice. Advancing the client cursor on the strength of that count could skip the very message the client needs next.

## Keep the starting cursor fixed

AstroIM's forward incremental pull queries each necessary layer from the original conversation cursor. It checks whether the merged results contain a continuous window beginning at the next expected sequence. The fast path looks for the page limit plus one, so a four-row request needs five consecutive positions to finish early and establish that more data exists.

Start with L1. Its two rows stay in an ordered map while the reader proceeds to Redis. The merge keeps the first row seen for each sequence. If the two copies of 104 carry different test labels, the L1 label survives. That precedence explains which copy a reader sees. A real disagreement between copies warrants checking their origin.

![Pulling from one cursor, merging by sequence and deciding where a page ends](./assets-en/diagram-1.png)

PostgreSQL can now supply 101 from the same requested range. The merged map holds 101 through 105. The response returns 101 through 104 with `maxSeq = 104` and `hasMore = true`. The spare row, 105, belongs on the next page. Visibility filtering happens after the raw page is sliced. A client that reconstructs its cursor from the last visible bubble could fetch the same filtered rows repeatedly.

## Remove 101 from the fixture

Keep 102 through 105 available. The final window check examines the server receive time of 102, the first available raw record after the gap. If that timestamp is missing or the message is still within the current 30-second grace period, the page stops before the gap. For this example the client retains 100 and receives `hasMore = true`.

After the grace period the implementation permits progress past the unused position. That choice accommodates an abandoned sequence lease as well as the possibility of an asynchronous write arriving late. The timeout alone cannot identify the cause of a gap. Preserve the original cursor, layer hits, arrival timestamp and returned watermark when investigating one. This rule governs the forward incremental reader. Paging backward into older history uses a separate path.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
