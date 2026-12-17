# Three different lifetimes behind a chat composer

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Three different lifetimes behind a chat composer](./assets-en/cover-16x9.jpg)

Type “See you at seven,” switch away from the conversation and come back. You expect to find your words waiting. The other person expects the typing indicator to disappear while you are away. And someone looking at the chat list expects its last-message preview to keep showing a message that was actually sent. Those expectations give three pieces of UI three different storage rules.

![Typing activity, private drafts and the confirmed conversation preview](./assets-en/diagram-1.png)

## A signal with an expiry

Typing activity answers a question about this instant. In the SDK contract it travels as a state message without waiting for an acknowledgment. Receiving it starts or refreshes a short-lived indicator on the peer's device. A stop signal can dismiss it and expiry handles a missing stop, including one lost when a phone goes offline. Replaying yesterday's typing events on reconnect would make the interface report activity that nobody is performing.

A useful test is to suppress a typing signal between two test accounts, then wait past expiry. Look at both the bubble list and the unread count. Neither should change with the appearance or disappearance of that indicator.

## A draft belongs to an account and a conversation

The app stores unfinished text locally under the pair of identifiers. Leaving the screen and reopening the same chat should restore the text. Switch to another account on the same device and open a chat with the same target. That input field should be empty. Leave a second draft in a different conversation under the first account to check that a successful send clears only the intended key.

A failed send is an important intermediate result. Someone choosing **Send** has expressed their intent, but the app still owes them a chance to retry those words. Clear the corresponding draft after success. Until then, retain their input.

## A preview describes the conversation's messages

The sidebar takes its last-message text from the confirmed conversation snapshot. Editing or recalling the last message changes what that snapshot should show. A product can add a local draft label beside the preview without publishing the unfinished words to the peer or writing typing activity into history.

The relevant work is on a development branch. Run the loss-and-expiry case and the account-switch and send-failure cases on the app build being evaluated. Each exercise probes a different lifetime, so a successful typing demonstration leaves draft persistence and preview behavior to verify separately.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
