# Leaving a voice room takes two exits

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Leaving a voice room takes two exits](./assets/cover-16x9.jpg)

A member confirms a voice-room invitation. Their name appears in the channel, but the media provider rejects the join. Another member backs out to the community page and keeps listening. The first name should disappear. The second still belongs on the roster. A single flag derived from the current screen cannot distinguish these outcomes.

## Track the actions that actually succeeded

In AstroIM, confirmation starts the join sequence. The client calls `enterChannel`, obtains RTC credentials for that channel, then uses the returned channel type to select a provider and join its media room. Cancelling before confirmation should leave the channel untouched. If the credential request or provider join fails after registration, undo the registration. Otherwise the next participant sees someone in the roster who never connected.

Once inside, listening and speaking have different prerequisites. A user can deny microphone permission and remain in the room as a listener. Registering them as a speaker requires a usable audio track. A participant who returns to the community page can keep the session minimized. Explicit Leave has a stronger contract. It releases the provider session and local media before calling `leaveChannel`.

![Community channel membership and the media room](./assets/diagram-1.png)

## Give moderation a precise scope

The proposed screen-sharing feature requires the user to choose a window or a screen. The planned host mute uses the community moderation permission, with channel overrides taking precedence over community roles. A host may mute members below their priority. A peer at the same priority remains eligible to speak. The client also needs to remember whether a member had already switched their own microphone off. Lifting a moderator's restriction should preserve that choice.

A short room test can expose several different defects. Cancel before confirmation and count channel registrations. Force a provider join failure after registration and inspect the roster. Join successfully, navigate back, listen, then explicitly leave and inspect both the microphone and channel membership. Use two participants when checking that audio actually crossed the network.

Web component tests cover cancellation, rollback, late microphone results and exit. Two-party audio on all three providers still needs verification. Screen sharing and host controls have an agreed permission design and await implementation. Tests for those controls should include a peer, a lower-priority member and a member who had muted themselves before the moderator intervened.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
