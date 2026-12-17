# IM Architecture Playbook by AstroIM

Production-grade Instant Messaging (IM) engineering deep-dives — covering reliable delivery, idempotency, per-conversation ordering, end-to-end encryption (E2EE), QR sign-in state machines, weak-network heartbeats, and high-concurrency storage.

> **Official Website & Live Docs**: [https://astro-talk.org/](https://astro-talk.org/)  
> **DEV.to**: [dev.to/astroim](https://dev.to/astroim) · **Hashnode**: [astroim.hashnode.dev](https://astroim.hashnode.dev) · **YouTube**: [@AstroIM_dev](https://www.youtube.com/@AstroIM_dev) · **X**: [@Loecmc](https://x.com/Loecmc)

---

## Published Lessons

### Series 01 · Reliable Messaging Engineering

| # | Lesson | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: |
| 01 | [IM Reliability 01: Why Your IM App Still Loses Messages Over TCP (And How to Build a 3-Stage ACK Loop)](./lessons/01-why-your-im-app-still-loses-messages-over/README.md) | 2 | — |
| 02 | [IM Reliability 02: Why Retries Create Duplicate Chat Messages (And How to Build End-to-End IM Idempotency)](./lessons/02-why-retries-create-duplicate-chat-messages-and-how/README.md) | 1 | — |
| 03 | [IM Reliability 03: Why Group Chat Messages Arrive Out of Order: Per-Conversation Monotonic `seq` and the Multi-Device Clock Trap](./lessons/03-why-group-chat-messages-arrive-out-of-order/README.md) | 1 | — |
| 04 | [IM Reliability 04: A chat client received message 103. Where are 101 and 102?](./lessons/04-a-chat-client-received-message-103-where-are/README.md) | 1 | — |
| 05 | [IM Reliability 05: One read position for a phone and a desktop](./lessons/05-one-read-position-for-a-phone-and-a/README.md) | 1 | — |

### Series 02 · End-to-End Encryption (E2EE) in Production

| # | Lesson | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: |
| 06 | [IM Reliability 06: Where does a chat message become readable?](./lessons/06-where-does-a-chat-message-become-readable/README.md) | 1 | — |
| 07 | [IM Reliability 07: Two conversations with the same person need different histories](./lessons/07-two-conversations-with-the-same-person-need-different/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-07-two-conversations-with-the-same-person-need-different-histories-32m7) |
| 08 | [IM Reliability 08: When Android can read its own ciphertext but iOS cannot](./lessons/08-when-android-can-read-its-own-ciphertext-but/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-08-when-android-can-read-its-own-ciphertext-but-ios-cannot-30ee) |
| 09 | [IM Reliability 09: Resuming an encrypted video at the right byte](./lessons/09-resuming-an-encrypted-video-at-the-right-byte/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-09-resuming-an-encrypted-video-at-the-right-byte-5f31) |
| 10 | [IM Reliability 10: Who writes the lock-screen preview of an encrypted message?](./lessons/10-who-writes-the-lock-screen-preview-of-an/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-10-who-writes-the-lock-screen-preview-of-an-encrypted-message-50m8) |

### Series 03 · Access Layer, QR Sign-in & Weak-Network Resilience

| # | Lesson | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: |
| 11 | [IM Reliability 11: QR sign-in has two clients and one decision](./lessons/11-qr-sign-in-has-two-clients-and-one/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-11-qr-sign-in-has-two-clients-and-one-decision-46bj) |
| 12 | [IM Reliability 12: A heartbeat that can tell when a mobile chat session has gone quiet](./lessons/12-a-heartbeat-that-can-tell-when-a-mobile/README.md) | 1 | [Read](https://dev.to/astroim/im-reliability-12-a-heartbeat-that-can-tell-when-a-mobile-chat-session-has-gone-quiet-3358) |
| 13 | [IM Reliability 13: Which address should a chat gateway use behind a proxy?](./lessons/13-which-address-should-a-chat-gateway-use-behind/README.md) | 1 | — |
| 14 | [IM Reliability 14: Reconnecting on a train takes more than a new socket](./lessons/14-reconnecting-on-a-train-takes-more-than-a/README.md) | 1 | — |

### Series 04 · High-Concurrency & Storage Architecture

| # | Lesson | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: |
| 15 | [IM Reliability 15: When a group chat outgrows the per-user inbox](./lessons/15-when-a-group-chat-outgrows-the-per-user/README.md) | 1 | — |

---

## About AstroIM

**AstroIM** is a self-hosted, industrial-grade IM infrastructure engineered for strict message ordering, cross-platform E2EE, weak-network resilience, and predictable private-deployment TCO.

Explore architecture guides, deployment docs, and live demos at **[astro-talk.org](https://astro-talk.org/)**.
