# What can a message write pipeline actually report?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What can a message write pipeline actually report?](./assets-en/cover-16x9.jpg)

An operator searching for a missing chat message has a sender receipt and a conversation sequence number. PostgreSQL has no matching row yet. Where should the investigation start? In AstroIM, the answer depends on which entry point handled the send. Two paths use local storage and a background writer, but put the sender receipt on different sides of task submission.

## Read the result as several observations

In the default write pipeline, the domain policy validates the message, resolves and normalizes the target, and supplies the information needed to assign a server message ID and a sequence. The enriched message goes to the local L1 store. The pipeline then attempts the sender acknowledgment, submits the persistence work when required, and returns a write result. Downstream forwarding can use the enriched message without allocating a second identity for the same send.

Two fields expose a distinction that a single success flag would erase. `ackSent` describes the acknowledgment operation. `persistEnqueued` describes queue admission. An approved skip can leave the latter false. An admission error deserves different handling even if someone looking at a chart would label both outcomes “not queued.” A database commit and a subsequent Redis index update, when configured, each require evidence from their own component.

![Validation, message identity and the acknowledgment point in a shared pipeline](./assets-en/diagram-1.png)

## Put a pause where the queue accepts work

Use a normal message with persistence enabled and give the test queue a gate. After local storage succeeds, hold the queue admission call. At this point an observer can check the acknowledgment attempt, even though the write result has yet to return. Release the gate, capture the two fields, and look up the server message ID after the background worker finishes. Record the sequence separately so the same row can be checked through conversation history.

Now send a well-formed message that fails domain validation. The local store and queue should receive zero calls for its ID. Finally, send an allowed message whose policy deliberately skips persistence and check that monitoring can tell it apart from queue failure.

The group send service provides a useful comparison. Its own method saves locally and submits the asynchronous database task before optionally acknowledging. When a sender reports a missing message, recording the entry point alongside the ID lets an operator distinguish “already acknowledged, still trying to enqueue” from “submitted, waiting for the worker.” Neither observation requires guessing how fast the database happened to be that day.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
