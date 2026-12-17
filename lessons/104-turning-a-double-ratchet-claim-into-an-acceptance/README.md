# Turning a Double Ratchet claim into an acceptance test

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Turning a Double Ratchet claim into an acceptance test](./assets/cover-16x9.jpg)

A team evaluating a chat service gets a screenshot of an administration page full of ciphertext. The same team wants to know whether a replacement phone can read last month's conversation. The screenshot answers one narrow question about what that particular page rendered. To answer the second question, follow a particular message through its lifetime and identify which device still holds the material to open it.

## Follow a message with a delivery receipt

Send the same harmless test sentence once in an ordinary chat and once in a device-bound encrypted chat. Record what the authorized recipient displays, what the service stores for each conversation and what goes out through the notification channel. The recipient should see the sentence in the encrypted conversation. The relay needs routing information and ciphertext. A receipt can identify a destination and a delivery time without containing any of the words in the sentence.

Record that metadata separately. Account relationships, timing and object size can remain visible. Verify the generic offline alert used for the initial one-to-one design as its own observation. A later proposal for richer device-generated previews would need its own evidence.

![Message keys, key erasure and fresh material in a ratcheted session](./assets/diagram-1.png)

## Give past and future messages separate tests

Forward secrecy depends on how a device advances its symmetric chains and erases obsolete keys. A later chain state cannot derive an earlier, erased message key. Document any skipped keys retained for out-of-order delivery, their lifetime and any readable message copies saved locally. Erasing a message key does nothing to a screenshot already in a photo library.

Post-compromise recovery has different preconditions. The device must become trustworthy again and the parties must process a ratchet exchange that introduces fresh secret material. Record when that happened before making a claim about later messages. Continuing access to an endpoint changes the result. So does trusting a new peer identity without the required verification after a reinstall.

Use one old test message and one new one to document each observer's access before and after a device reset. Track the identity verification step, the handling of retained keys and the recovery dependency. AstroIM's phase-one material covers device-level one-to-one encryption and the relay's role. Cross-device backups, retention of routing metadata and protection of external plaintext copies each require separate evidence. Those observations give a reviewer concrete answers to the questions a phrase like “military-grade” leaves open.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
