# How three minutes of conversation become one chat message

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![How three minutes of conversation become one chat message](./assets-en/cover-16x9.jpg)

Dial at 10:00:00, answer at 10:00:20 and hang up at 10:03:20. The call history should say three minutes. If the caller cancels at 10:00:19 instead, the call ends without an acceptance timestamp, and history should show zero seconds. To reconstruct either result later, the server needs to know which state transition actually happened.

## Take the timestamps from the call record

When an active call ends, the server computes the difference between its end time and acceptance time. The twenty seconds of ringing have their own place in the timeline. They never enter the duration calculation. Keeping both timestamps on the server also makes the result independent of how far apart the clocks on the two phones happen to be.

Cancellation, rejection, timeout and normal completion have distinct terminal states. Store the outcome under the application and call ID so that repeated events refer to the same call. Clients can then render the appropriate outcome. A missed invitation with zero duration ought to read differently from an answered call whose media session lasted only a moment.

![From call termination to a durable conversation entry](./assets-en/diagram-1.png)

## Find the point where recovery stops

Ending the session clears busy state and call indexes. The service records a terminal event awaiting handoff in that same atomic operation. If the node stops before dispatch, a later scan can hand the event to the history processor. Reprocessing the call reuses the same `client_msg_id`, allowing the message store to suppress duplicate history entries.

An acknowledged handoff establishes that the asynchronous processor accepted the work. A later failure in external routing or the database can still leave the conversation without its history message. The current path lacks an end-to-end retry for those later failures. During acceptance, inspect both the cleared busy reservation and the actual stored message. Checking only whether the user can dial again would miss lost history.

Replay a terminal event for the three-minute call and count its entries in the conversation. Repeat with the cancellation at nineteen seconds. Finally disconnect both parties without a hangup or a provider confirmation that the room was left. In the current design the four-hour active-session expiry can free the busy reservation without producing an `ENDED` record. Observe when the accounts can dial again. Then look up the history entry and ask which state transition could have supplied its end time.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
