# Testing a chat app before a mainland China store submission

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Testing a chat app before a mainland China store submission](./assets/cover-16x9.jpg)

A reviewer opens a clean install, sees a privacy prompt and taps Decline. The screen closes neatly. Did the push SDK already read a device identifier? Neither the prompt nor a screenshot can answer that. A release team preparing an IM app for distribution in mainland China can catch this class of discrepancy by testing the signed package, its declarations and the service behind each user control together.

## Start with the submitted artifact

Read the Android application ID and signing certificate fingerprint from the actual release package. Compare them with the values recorded for that submission. Check the iOS bundle identifier in the same way. A build signed with a development certificate can behave perfectly on a test phone and still describe a different application identity.

Give the reviewer the correct product context. In an employee-only deployment, verify that an unaffiliated visitor cannot register and that the sign-in page explains who can enter. With open groups or public posting, document how those features work. The release owner can then match the evidence to the target store's filing and assessment requirements for that product.

![Signed package, privacy and safety workflows, and reviewer access for a chat release](./assets/diagram-1.png)

## Follow consent into dependency initialization

Start with fresh application storage. Observe sensitive API access before the consent decision, after declining, and after accepting. Include transitive dependencies in the inventory. A push package may bring its own analytics component. Compare the observed data, purpose and provider with the disclosures, and inspect the packaged iOS privacy manifests alongside the dependency list.

Tap the microphone only after a successful text exchange, then decline access. Text chat should still work. This makes a permission failure visible in the feature that needs the microphone and lets the reviewer continue testing the rest of the app.

## Take one report all the way to a moderator

Send a synthetic message between two test accounts. From the recipient's conversation, report the message. Verify that the moderator sees the selected item, reason and sufficient context, and that the resulting action is recorded. Next, block the sender and try another delivery. Check the server's decision and the recipient's inbox. Reporting and blocking have different consequences for the two users.

Finally, run self-service account closure from settings. Check identity verification, the effective closure time, subsequent sign-in and the handling of linked sign-in grants where applicable. Record the disposition of profile data separately from any records subject to an approved retention policy. Supply a review account and reproducible steps for the specific release. Those steps let reviewers observe the same behaviors the team described in its submission.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
