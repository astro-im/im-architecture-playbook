# Two conversations with the same person need different histories

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Two conversations with the same person need different histories](./assets-en/cover-16x9.jpg)

On a replacement phone, a user opens a chat with a colleague. Monday's discussion syncs from the cloud. Tuesday's messages belong to an encrypted session tied to the old device. Wednesday's messages sync again. A shared history cursor has a problem. Treating Tuesday as missing can trigger repeated fetches. Advancing past it makes those unreadable entries look like successfully recovered history.

A messaging client can offer both experiences while giving each conversation an identity and a lifetime of its own. The distinction matters wherever a component asks for the next message, generates a preview or clears a history.

![Separate history policies for ordinary and encrypted conversations](./assets-en/diagram-1.png)

## Route each conversation by type

In this design, the ordinary conversation has a stable ID for the two accounts and a cursor for cloud history. The encrypted conversation has a separate ID for its session generation and records the peer device. A new encrypted session can start with its own sequence while the old generation is archived under the user's retention policy. A normal chat with the same colleague keeps its position in the inbox.

At the relay, ordinary messages can feed history search and summaries. Encrypted envelopes go to a mailbox scoped to the session and destination device. A server acknowledgment tells the sender that the mailbox accepted an envelope. A device acknowledgment tells the relay that this recipient committed the message locally. These are different milestones. After the second one the relay can clear that copy. A separate expiry policy covers devices that never return, with 30 days as one example.

## Make receipt one durable operation

The recipient first checks the message identifier for a duplicate. For a new envelope it authenticates the conversation ID as associated data, decrypts the body and saves the result in the local encrypted database. In the same transaction it advances the ratchet state. Only after commit does it acknowledge delivery. If the acknowledgment is lost, the relay may send the same envelope again. The stored identifier lets the client acknowledge it without advancing the chain twice.

An acceptance test can exercise both conversations in one sitting. Send one line to each, reset just the encrypted session, then search the cloud history and inspect both cursors. The ordinary line should remain searchable. The cloud index should contain no encrypted body, and starting a fresh session should leave ordinary history intact. An account-level block can still apply to both conversations. The contact relationship and the two history policies have different jobs.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-07-two-conversations-with-the-same-person-need-different-histories-32m7) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
