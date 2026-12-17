# How many calls does one page of relationship counts need?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![How many calls does one page of relationship counts need?](./assets-en/cover-16x9.jpg)

An admin page lists users with their friend, group and community counts. Rendering a row at a time can turn a fifty-user page into 150 calls. A second problem is quieter. When one counting service fails, a zero in the table can look as authoritative as a successful answer. The aggregation code has to account for both request volume and what the result means.

## Count distinct users before issuing requests

AstroIM's UserRelationCountAttacher starts with the current page. It extracts nonempty user IDs, removes duplicates and returns immediately if no valid IDs remain. For each of the three relationship types it requests at most 100 IDs per batch. Every call carries the app context so an ID is interpreted within the correct tenant.

For N distinct valid IDs, the planned call count is three times the ceiling of N divided by 100. With 100 IDs, each service gets one batch. With 101, each gets two, for six calls in all. Adding a duplicate row or an empty ID to that same page does not create another batch. Six is a consequence of the batching rule. Elapsed time depends on the downstream responses and has to be measured.

![Deduplicating a page of user IDs and joining three batched count results](./assets-en/diagram-1.png)

## Join on identity when the calls finish

The three paths execute asynchronously. Each contributes a map from user ID to its count. Walk the original list to attach the results. If the group service finishes first, its first result still belongs to the user in its map key. If one user occupies two rows, the lookup runs once and both rows receive the same value. The original order and row count survive the enrichment.

## Make a zero explainable

The implementation fills a missing map entry with zero and handles exceptions per batch. Exercise 101 users and make only the second group-count batch complete exceptionally. The first hundred group counts should survive. The final user's group count should fall back to zero, while friend and community counts still come from their own successful calls.

Use another fixture with a person who genuinely has friends and belongs to no groups. Both group cells may show zero. Inspect the downstream result and the recorded failure alongside the UI to tell them apart. This method has no timeout of its own. A call that stays pending is different from one that returns an exception or an empty response. Test those outcomes separately before making a claim about how long a partially degraded page takes to render.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
