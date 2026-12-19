# Five Years of Chat History Behind One Scrollback Cursor

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Five Years of Chat History Behind One Scrollback Cursor](./assets-en/cover-16x9.jpg)

A user opens a conversation on a new phone and scrolls back three years. The client knows the conversation and the oldest message on screen. Those two values are enough to request the preceding page, even if that page now lives in an archive.

Consider a capacity model of 50 million messages per day at roughly 1 KB each, index included. Five years is about 91 billion messages and 90 TB before replication, or about 270 TB with three copies. Do not add index bloat a second time. If volume is flat, the newest 30 days are about 1.6% of bytes, the rest of the first year about 18%, and anything older than a year about 80%. That 80% is a space share. A cost cut still depends on the price of each tier. The design assumes about 95% of history reads fall within the most recent 30 days, about 4.5% fall between one month and one year, and fewer than 0.5% reach back beyond a year. Those figures only motivate the proposed boundaries. A deployment needs its own read-age distribution and storage prices.

## Keep one conversation together

Hashing the conversation ID routes a history request to one logical shard. Hashing individual message IDs could scatter a single page across all 64 shards in this example. Inside each monthly hot table, a clustered key on `(conv_id, seq)` puts adjacent positions together in index order. To fetch the 50 messages before the current screen, the query can seek directly to the cursor.

```sql
SELECT seq, msg_id, payload
FROM hot_messages
WHERE conv_id = ? AND seq < ?
ORDER BY seq DESC
LIMIT 50;
```

## Move the data and keep the cursor

The proposed hot tier keeps the last 200 messages in Redis and the first 30 days in an SSD-backed database. Compressed warm storage serves the rest of the first year. For years one through five, immutable objects hold blocks grouped by shard and month. A sparse index maps a conversation and sequence range to an object key, byte offset and length. A range read can then retrieve the relevant compressed block. The design suggests caching that block for ten minutes when a reader scrolls back and forth.

![Hot, warm and cold tiers for a conversation archive](./assets-en/diagram-1.png)

Suppose the hot tier returns 12 eligible messages at a monthly boundary. Request the remaining 38 from the warm tier, strictly below the oldest sequence already collected. Apply the user's clear-history watermark at every tier. That lets a user clear their view while the archived block stays immutable.

Before retiring an old monthly table, compare row counts and checksums with the transferred data. Then request a page that crosses its boundary and another that reaches a cold block. Check order, duplicate IDs, the clear watermark and the next cursor. This is a five-year storage design exercise. AstroIM's ordinary message pull path uses PostgreSQL with hot reads from local memory and Redis. Whether a particular deployment serves archives requires tracing its configured reader.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
