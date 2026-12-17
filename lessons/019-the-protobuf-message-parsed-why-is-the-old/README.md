# The Protobuf message parsed. Why is the old chat screen blank?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The Protobuf message parsed. Why is the old chat screen blank?](./assets/cover-16x9.jpg)

A new client release adds a short summary to each message. Both generations can decode the updated Protobuf payload, so the schema change appears safe. Then a newly upgraded phone opens an older conversation and renders a column of empty previews. The message body survived. The new UI simply treated the missing summary as a string ready for display.

## Write down what absence means

Give the summary a fresh field number and decide what the application should do when an old producer omits it. In this example, generating a preview from the existing body preserves the original behavior. If an explicitly empty summary means something different from an absent one, choose a field representation that lets the consumer distinguish the two. A new producer should keep sending the original body while supported old clients depend on it.

A field number is part of the wire contract for historical messages. Once a field is permanently removed, reserve its number and name. Reusing the number for another boolean may leave both decoders perfectly happy while silently changing what an older client displays. Similarly, an added enum value needs a sensible path through each supported reader's application code.

![New and old Protobuf producers and consumers under test](./assets/diagram-1.png)

## Exercise both directions with saved messages

Keep a fixture from before the change. Read it with both versions and assert the rendered body and preview. Create a fresh fixture with the new producer, feed it to the old reader and verify the original display still works. The new reader should also demonstrate the new behavior on that fixture. Between them these four combinations test a baseline, a missing field, an unfamiliar field and the new feature itself.

## Include the server that rewrites messages

Some chat records travel through a history service that decodes a message, builds a new object and serializes it again. Other deployments convert records to JSON for storage. Either path can change which fields survive for a downstream reader. Send the new fixture through the actual intermediary and reopen it with the new client. Check the summary and the original body at the destination, including after a storage round trip if that is how clients load history.

Use these results to choose a rollout order and decide when it is safe for clients to rely on the new field. A parse-success metric cannot answer that product question.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
