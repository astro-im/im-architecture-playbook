# A moderator lifted the mute. Why is the next message still rejected?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A moderator lifted the mute. Why is the next message still rejected?](./assets-en/cover-16x9.jpg)

A support agent sees “restriction lifted” in the moderation console. The user can sign in and read history, but their next attempt to post still fails. There are two questions worth asking before anyone changes the account again. Which action did the original restriction govern, and which version of that restriction reached the service handling the send?

## Name the restricted action

A global speaking mute governs sending messages. A login suspension has a different enforcement point, as does a restriction inside one group. A profile risk marker supplies a warning to other people viewing the account. The subject's own profile omits the warning. A moderator can remove a mute while leaving that marker active. Looking up the account from the moderator's view alone cannot establish what the user may do.

For a temporary restriction, record who applied it, its scope, the reason, and when it expires or was lifted. For an indefinite restriction, record the explicit release event. Those records let support distinguish an actual second moderation decision from a cached value that returned late.

![Account restrictions and cache refresh ordering](./assets-en/diagram-1.png)

## Make the stale read arrive last

Consider one account whose mute is active. A local cache miss starts a read from Redis. Before the response arrives, an authorized administrator lifts the mute and the service updates its local state. The delayed response still describes the earlier restriction. If it can overwrite the fresh entry, the next message gets rejected even though the console shows the correct history.

The documented global-mute implementation invalidates in-flight refreshes for that account when a restriction is imposed or lifted, or when a database lookup repopulates local state. Test both directions with a delayed test double. First release a stale “muted” read after an unmute. Then release a stale “allowed” read after a new mute. Inspect the result of the next send in each case.

Keep the profile marker in place during these tests. Read the profile as the subject and as another test user, exercise sign-in separately, and preserve the timing of the two cache reads in the fixture. This gives each symptom an owner and leaves evidence of the exact sequence that caused a decision to change.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
