# Who writes the lock-screen preview of an encrypted message?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Who writes the lock-screen preview of an encrypted message?](./assets-en/cover-16x9.jpg)

A phone lights up on a conference table with the first line of a confidential message. Two choices determined who could read that line. One was where the preview was composed. The other was whether a locked device was allowed to display it. End-to-end encryption of the chat body settles neither choice by itself.

In a device-generated preview design, the relay sends a wake-up hint or a small ciphertext envelope through the push provider. The alert already contains a safe default such as “New encrypted message.” Sender names, avatars and snippets stay out of the provider payload. The default can go straight to the screen if the handset cannot run application code.

![A generic push is enriched on the device under its preview policy](./assets-en/diagram-1.png)

## Two processes may receive the same message

An iOS Notification Service Extension can enrich an eligible mutable alert locally. It shares access to a protected database and the required Keychain items with the main app. Either process might receive the same envelope as the user opens the app. Looking up the message ID, advancing the ratchet and committing the decrypted message must agree across those processes. Use a shared transactional store and interprocess coordination so a duplicate can use the committed result.

The design exercise budgets roughly 24 MB and 30 seconds for the extension, with an eight-second example timeout for fetching ciphertext. These are planning values for the exercise. Check actual behavior on supported devices. A short inline ciphertext of up to 2 KB in this design avoids an extra request. If the extension expires or protected keys are unavailable before the first unlock after reboot, the generic alert remains usable. The main app can resume delivery later.

## Let the device choose what is visible

An Android data message can reach an app handler that decrypts locally and posts a notification, subject to device and operating-system restrictions. A vendor channel that displays alerts directly can use the same generic copy. The sender's identity and message body stay inside the encrypted delivery path.

A successful decryption still leaves the display decision. Offer a generic alert, a sender-only display or full content subject to the user's unlock and preview settings. Exercise those settings with the phone locked, after reboot and while foreground delivery races the extension. Check the outgoing provider payload as well as the screen. Finally, clear delivered notifications when the user wipes encrypted history and inspect diagnostic logging for accidental copies. A private-looking lock screen alone tells you little about what the provider received.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-10-who-writes-the-lock-screen-preview-of-an-encrypted-message-50m8) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
