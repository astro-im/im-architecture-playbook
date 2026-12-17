# A two-account smoke test for chat recovery

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A two-account smoke test for chat recovery](./assets-en/cover-16x9.jpg)

The health endpoint is green again. A phone that remained connected throughout the incident can still send. Before restoring traffic, try a fresh session through the repaired entry point. The old socket and the health probe exercised different paths from the one a returning user will take. Two test accounts and three identifiable messages are enough to check the difference.

![Paired accounts, matched message IDs and recovery of an offline message](./assets-en/diagram-1.png)

## Establish a clean starting point

Use independent accounts A and B in a pre-created private test conversation. Give the run an anonymous identifier and assign a distinct message ID to each synthetic send. Record the entry point and observation window. This makes it possible to tell a delayed message from an earlier rehearsal apart from a successful current send.

Check the basic probe, then ask the navigation service for the available login method. Its response exercises the call to the application service. Authenticate both clients through the intended entry point. If a client succeeds only by reusing an existing connection elsewhere, record that result separately and keep fresh authentication open as an outstanding check.

## Make the live test go both ways

Send the first message from A to B. Record its ID and count appearances in B's conversation. Send the second message from B to A and collect the same evidence on A. A sender acknowledgment gives you a timestamp to compare with the recipient observation. Counting received copies also catches duplicate display. Reopen the conversation and check that each expected message remains in history.

One direction can work while the other fails. Preserve each pair of sender and recipient observations so the incident record identifies the affected direction and stage.

## Introduce a gap on purpose

Disconnect B. Only after B is offline, send a third distinct message from A. Reconnect and authenticate B, reopen the original conversation and allow the agreed catch-up interval. Check that the third message appears once in the expected position relative to the earlier two. A fresh message delivered after reconnection would leave this offline interval untested.

Record missing IDs, duplicate appearances and any outcome still pending at the deadline. The result identifies the entry point, account pair and window for which authentication, live delivery and offline recovery were observed. That is a concrete basis for the release decision and a reproducible starting point if one stage fails again.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
