# Where does a chat message become readable?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Where does a chat message become readable?](./assets/cover-16x9.jpg)

Alice sends Bob a message while his phone is offline. Their messaging service uses TLS 1.3 and encrypts its database volumes. Could someone with access to the running delivery service read the message? Follow it to the gateway. TLS ends there. If the client sent readable text inside that connection, the application can read it before writing anything to disk. Disk encryption leaves that application permission intact.

In an end-to-end encrypted conversation, Alice encrypts the body for Bob's device before it enters the TLS connection. The service can queue the envelope and see the routing information needed for delivery. Bob's device holds the private material required to read the body. That changes where developers can implement content search, history and previews.

![Who can read a message across the sender, relay and recipient](./assets/diagram-1.png)

## Starting a conversation while Bob is offline

X3DH is one model for asynchronous setup. Bob publishes an identity public key, a signed prekey and a supply of one-time public prekeys. Alice checks the signed prekey against Bob's identity key and generates an ephemeral key pair. Three Diffie-Hellman agreements contribute to the initial secret, with a fourth when a one-time prekey is available. Bob can reconstruct the same secret using his private material and the public information delivered with the initial message.

A signature establishes consistency with the identity key Alice received. A fingerprint that Alice and Bob can compare independently helps establish whose key it is. A changed fingerprint after reinstallation deserves a visible decision in the conversation.

## What happens to the next hundred messages?

A single fixed conversation key would expose old and future messages together if it leaked. The Double Ratchet's sending and receiving chains derive a new message key at each step. Once the old chain state and used keys have been erased, the current state cannot recreate those earlier keys. A subsequent DH ratchet step can also mix in fresh secret material. Recovery depends on fresh material remaining private and the affected endpoint returning to a trustworthy state.

Delivery order complicates erasure. If message five arrives before four, a receiver may retain the skipped key briefly. An example policy caps a single gap at 1,000, stores at most 2,000 skipped keys and expires them after seven days. Those are storage and availability choices. Test a late fourth message and a duplicate fifth message, then restart the client. The saved message and the advanced ratchet state should reflect the same committed transaction. That check connects the protocol model to a property a user can observe.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-06-where-does-a-chat-message-become-readable-tls-vs-e2ee-3nm7) · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
