# Three sends reveal where direct and group chat need different policies

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Three sends reveal where direct and group chat need different policies](./assets-en/cover-16x9.jpg)

Have Alice send “please confirm” to Bob, let Bob reply, then have Alice send the same text to project group G. All three bodies can use the same serialization format. Their sequence numbers, admission rules and recipient selection depend on information that the format cannot supply. These three sends make a better test of a shared writing interface than a single successful insert.

## Locate the conversation before allocating a position

A domain write policy exposes `resolveTargetId` and `normalizeTargetId`. For a direct chat, resolving the addressee gives Bob in the first send and Alice in the reply. Normalization needs to put both directions into the same conversation scope so that the reply can continue its history. A group send already has G as the conversation target. Capture the resolved target, normalized scope and resulting sequence for each of the three sends. In an isolated fixture the two direct messages should read back in order from one conversation.

Permission has its own inputs. Direct chat applies its domain checks. Group chat can inspect a membership or speaking restriction, and the default handler also allows additional validators. Send a message as a test member who cannot speak. Observe the rejection at the domain boundary and verify that neither the local message store nor the forwarder receives that message. Repeating the test with an eligible member makes a missing validator easier to spot.

![Domain validation, the actual write path and recipient selection](./assets-en/diagram-1.png)

## Trace the implementation on each side of the interface

The common engine describes stages for saving locally, queuing PostgreSQL work and updating a Redis history index after persistence. The group send entry has a concrete sequence of its own. It enriches the group message, saves it to the local repository, submits asynchronous database work, then optionally acknowledges the sender. The existence of a domain policy interface is useful for sharing contracts. To establish that an entry uses the default pipeline, trace the calls from that entry.

Forwarding has another domain choice to make. Direct chat starts with one known recipient. Group routing uses G to look up eligible current members. In the fixture, record the selected user's ID for the first two sends and the chosen members for the third. Put those alongside the normalized scope and validation result. Someone reviewing a change to the shared writer can then see which outcomes the common contract protects and which require tests through the group service itself.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
