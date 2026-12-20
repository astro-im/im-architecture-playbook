# One writer per conversation keeps sequence numbers meaningful

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![One writer per conversation keeps sequence numbers meaningful](./assets-en/cover-16x9.jpg)

Two gateways accept messages for the same room. One reserves sequence 101 and pauses for 50 milliseconds. The other reserves 102, commits it and sends it downstream. Both increments were atomic. The reader still sees a gap and asks the server for a message it cannot yet return. At 200 messages a second in a busy room, that read traffic can arrive while the writers are already competing for resources.

## Give the conversation a mailbox

Hash the conversation ID onto a consistent hash ring at each gateway. Virtual nodes spread a machine's share across the ring. With a stable topology, sends from both gateways reach the same logical owner. There, a bounded FIFO mailbox feeds a single consumer for that conversation. Different conversations can progress concurrently. Within one mailbox, the owner defines the accepted order, including the order between two concurrent senders whose device clocks disagree.

![Conversation routing from the gateway to the owning actor](./assets-en/diagram-1.png)

The owner loads the highest committed sequence from conversation metadata on activation. A monthly message table is the wrong place for `SELECT MAX(seq)`. It can assign 101 through 115 when fifteen messages are already waiting, then commit them as one batch. The example drains at most 32 queued items and does not wait to fill a batch. At 200 messages a second, about two arrive in 10 milliseconds, so fifteen means the mailbox was already about 75 milliseconds behind. Waiting to fill a batch during quiet periods would penalize the first sender. After the commit, acknowledge and hand off messages in sequence. If the write fails with an uncertain outcome, reconcile the durable position before allocating again. An idle timeout, ten minutes in the example, lets quiet rooms release their actors.

## Change owners without creating a second writer

A topology change is where the in-memory counter needs help. Give the routing table an epoch. Drain the old owner's accepted work, then redirect subsequent traffic. The replacement must hold the current ownership grant and read the committed position before taking its first send. Enforcing that grant on writes fences off an old owner that wakes up late. A unique database key on the conversation ID and sequence catches a duplicate allocation. A losing actor stops and rechecks ownership.

Test the handoff with a batch in flight. Compare the stored sequence range with the ordered downstream handoff and check that an uncommitted batch produced no success acknowledgments. Track delivery to devices separately because network arrival can still differ. If one unusually busy room exhausts its owner's capacity, pin that room to a dedicated pool. Adding virtual nodes spreads many rooms around the ring but leaves each room's single-writer constraint intact.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
