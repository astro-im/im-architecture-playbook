# One group for two taps on Create

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![One group for two taps on Create](./assets-en/cover-16x9.jpg)

Three colleagues select each other, name their group and tap Create. Ten seconds later the spinner gives way to a timeout. A second tap might be the first request to reach the service, or it might follow a successful write whose response disappeared. The group name cannot tell the client which happened. Two legitimate groups can share a name.

## Keep an identifier for the user's attempt

AstroIM's CreateGroup operation accepts a client_nonce. Generate it for the current creation attempt and keep it while the outcome of that attempt is uncertain. If the original selections are still on screen and the user retries, send the same value. The service can look up the first success using the tenant, acting user, create operation and attempt identifier, and return the original group ID.

Changing the name, changing the participants or leaving the selection flow and starting again opens a new attempt. Reusing a previous key with different inputs yields a parameter error. This protects the person who edits the group before confirming it from receiving the result of an earlier, different choice. Older callers that omit the nonce keep their existing behavior and lack this replay guarantee.

![Group creation replay, scoped message search and unread mentions](./assets-en/diagram-1.png)

## Test the response you cannot see

In a controlled fixture, allow the initial write to complete and withhold its response from the client. Tap Create again from the same selection screen. Compare the group IDs from the first server result and the replay, then change one participant and begin a fresh attempt. Checking only how many identically named rows appear in a sidebar would conflate the two experiments.

The same group makes a good fixture for two related read paths. Put the phrase “weekly report” in this group and a second group, and mention the test user only in the first. Full-text search should find both matching messages. Restrict it to one conversation and only that conversation's hit should remain. Open the user's unread mentions, read the mention and repeat both searches. The unread mention should clear while the words remain searchable in message history.

Each observation has a different unit of identity: the create result has a group ID, a search hit belongs to a conversation and a mention belongs to its recipient. Development evidence covers the create changes and the search and mention interfaces. A real-device timeout replay and end-to-end checks of both read paths still need their own observations.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
