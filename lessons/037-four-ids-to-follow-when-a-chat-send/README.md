# Four IDs to follow when a chat send is retried

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Four IDs to follow when a chat send is retried](./assets/cover-16x9.jpg)

Alice sends “arrived” from her phone. An application request times out and the outbox tries again. The request log contains two entries, yet the conversation shows a single bubble. Counting requests cannot settle whether the database contains one message or two. Start by giving the two attempts names and noting which identities survived the retry.

Call the application correlation IDs R1 and R2. Each identifies the caller waiting for a reply to a particular attempt in this example. A transport-level retransmission can have its own rules, and an MQTT packet identifier belongs to a protocol exchange on its connection. Neither field tells the database that Alice intended to send only one chat message.

## Follow the identity the outbox kept

Give the original chat message a client ID of C7. On the second application attempt, the outbox reuses C7. The direct-message table enforces uniqueness on `(app_id, from_user_id, client_msg_id)`. Query those three values together. The table's auto-increment row key serves a separate purpose. If the retry logic creates a new client ID while rebuilding the message, it has also changed the input to the uniqueness check.

Two more fields become useful downstream. The server message ID locates the stored message and correlates it with a forwarding record. The conversation sequence places it in a particular history stream and identifies gaps during catch-up. A collision on a sequence position merits inspection even if the application has also seen a duplicate client ID elsewhere.

![Request correlation, server identity and conflict checks in a retried send](./assets/diagram-1.png)

## Make the in-memory filter meet the database constraint

The batch writer also filters duplicate client IDs using an in-memory set. Its comparison uses the ID alone. Whether this is safe depends on how the upstream code groups messages into a batch. Two different senders may both choose C7 without violating the direct-message table's composite constraint.

Use three fixtures. First, place Alice's two attempts in one batch and record the count before and after filtering. Then send the same pair in separate batches to exercise database uniqueness. Finally, place Alice's C7 and Bob's C7 together. Check whether that input can reach the writer through the normal batching rules and query the database under each sender. Report which identity was present on each surviving row and which sequence it occupies. Those observations distinguish an intentional retry from an accidental drop across senders and give a missing-message investigation somewhere specific to start.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
