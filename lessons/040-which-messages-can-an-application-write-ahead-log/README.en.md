# Which messages can an application write-ahead log recover?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Which messages can an application write-ahead log recover?](./assets-en/cover-16x9.jpg)

Imagine three messages when a messaging process exits. A is waiting only in an in-memory queue. B has a complete record in an application write-ahead log, synchronized to disk. C already has a committed database row, but the consumer checkpoint still points behind it. Asking whether “the WAL survived” gives one answer for the file and three different answers for these messages.

## Establish where recovery can start

This is an acceptance exercise for an application-level log design. Verify that the send entry under test actually appends to that log. An ordinary group send that saves locally and submits an asynchronous PostgreSQL task has its own acknowledgment contract. The database's internal WAL also serves a different purpose from an application log of pending work.

Give each message a synthetic business identity. For every application log entry, record its file, offset, validation data and the highest position covered by a completed synchronization. Appending bytes to a buffered file and completing `fsync` are distinct events. With grouped synchronization, an entry can be visible to a reader while the operation that establishes the promised durability is still pending.

![Three recovery positions for memory, a synchronized log and a lagging checkpoint](./assets-en/diagram-1.png)

## Stop at the boundary being tested

For A, restart and look for its identity in both the persistent log and PostgreSQL. If neither contains it, the application log has no input to replay. A client outbox might be able to retry using the original intent. Verify that mechanism separately.

For B, resume from the checkpoint and verify the complete record at the recorded offset. Run the consumer and query the database by the original business identity. A successful restart establishes that this record could be read and processed on the same readable disk. Power loss during a batch sync and loss of the disk require separate failure models.

For C, expect the old checkpoint to bring the consumer back to an already processed entry. Compare its business identity with the stored row. An unrelated message occupying the same conversation sequence is a conflict requiring investigation. For a genuine replay, the exercise passes when the body remains stored exactly once and the checkpoint moves beyond the entry. Preserve the offset for any failed record so a later retry can be traced.

If the product promises durable acceptance to the sender, include the receipt timestamp and synchronized log position in the evidence for each case. Those observations establish which messages had crossed the promised boundary when the process stopped.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
