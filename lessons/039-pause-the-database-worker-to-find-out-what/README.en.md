# Pause the database worker to find out what a group send receipt means

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Pause the database worker to find out what a group send receipt means](./assets-en/cover-16x9.jpg)

A group announcement shows “sent” on its author's phone. The database query used to investigate it finds no row yet. On the next run, the database insert finishes before the application sends its receipt. Both observations fit AstroIM's group send path. A fast worker can win the scheduling race even if the caller never waits for it. To find the promise made to the author, control the race.

## Find the handoff to the executor

The group service applies domain checks, assigns a server message ID and a group sequence, and enriches the message. Its send method saves that message to the local L1 repository synchronously. Next, `persistGroupMessage` submits a task containing the PostgreSQL insert. The outer method continues and checks `needSendAck`. When the flag calls for a receipt, the sender's request can receive its response. The method also supplies the processed message for subsequent forwarding.

Submission and execution have different owners. Only the task calls the database repository and records its success or failure. The local save and submission explain how far the calling thread got. They leave the database outcome open, and the sender receipt says nothing about a recipient's connection or reading activity.

![Group send receipts follow task submission while device delivery is tracked separately](./assets-en/diagram-1.png)

## Run the send with a parked worker

Substitute a test executor that accepts tasks but holds them until released. Send a normal group announcement requiring a receipt. Record the server ID and group sequence. Check that L1 contains the enriched body, that the executor accepted its task and that the sender received the correlated response. At the same observation point, assert that the PostgreSQL insert method has zero calls. Now release the task and query the database by server ID.

In a second run, make the database repository fail inside the worker. Find the asynchronous error for the acknowledged ID and inspect the row count. For a third case, send an internal message whose contract disables the reply. Check the local and database paths again with the receipt flag recorded. Absence of a reply has a different meaning in this case.

For operations, time the local save, the wait between submission and worker start, the database commit and the sender acknowledgment separately. If send latency looks healthy while announcements appear late in history, the executor wait and the commit timestamps are the first two measurements that can distinguish a queue backlog from a slow insert.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
