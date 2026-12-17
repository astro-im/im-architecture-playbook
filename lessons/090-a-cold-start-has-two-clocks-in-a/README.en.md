# A cold start has two clocks in a chat app

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A cold start has two clocks in a chat app](./assets-en/cover-16x9.jpg)

Kill the app, reopen it with the network off and look for yesterday's messages. Now turn the network on and send a new one. The first action reads a local database. The second needs a connection that the service has authenticated for this user. One spinner for both makes it difficult to tell which part of startup needs work.

**TL;DR** Measure local readability and authenticated readiness independently. Each depends on different persisted state and can fail on its own.

## Open the right user's database

The native SDK accepts an application data directory before initialization. The Android host supplies it because the native library does not own the application's Context. Scope the user database to the environment, application and account. Signing back into a test account should never expose the previous account's conversation rows, even briefly during startup.

A process can close its connection while leaving the database intact. An older version that kept messages only in memory has no file to migrate after process death. In that case a fresh history sync can recover only the messages the service still retains.

![Local history and authentication during a cold start](./assets-en/diagram-1.png)

## Restore the identity behind the connection

The in-memory session disappears with the process. The app reads the credentials associated with the current environment and device from platform secure storage. When they need refreshing, persist the replacement before starting authentication. Authentication binds the connection to the user. Only then should account-specific synchronization resume.

Distinguish a network interruption, which can leave a credential usable for another attempt, from an explicit revocation that ends the session. Tag an outstanding authentication attempt with its session generation so a late success after logout cannot restore the old user. A network handover while the process is still alive follows the SDK's reconnect path. Starting another login loop from the page introduces a second owner for recovery.

## Check what happened to pending sends

A retry timer in memory disappears too. On reopening the store, a record with a server sequence stays sent. An unconfirmed record left queued or sending enters a failed state for explicit retry under this recovery contract. Check what the user sees for both records before attempting another send.

Record the time to the first readable cached message and the time to successful authentication. Repeat with an empty store, an expired credential and a different account. Report the device and starting conditions with any timing claim. A fast cached screen is meaningful even when the network is unavailable.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
