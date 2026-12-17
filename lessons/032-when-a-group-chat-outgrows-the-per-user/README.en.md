# When a group chat outgrows the per-user inbox

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When a group chat outgrows the per-user inbox](./assets-en/cover-16x9.jpg)

A room with 2,000 members can turn 100 messages per second into 200,000 inbox index inserts per second. Those are logical rows. Batching can reduce the number of database calls, but the rows still consume space and eventually have to reach the replicas. Before sizing the next shard, ask which of those 2,000 people will actually open the conversation.

## Give each index a specific reader

A personal inbox is convenient for someone returning after a day offline. The client sends its last user-level sequence number and pages forward through one stream, even if the messages came from fifty conversations. Store the payload once in a content table. Each inbox row needs only the user, the sync sequence, the conversation and a reference to that payload. An index entry of a few dozen bytes makes copying one to every member of a small team affordable.

A shared group timeline makes a different promise. Appending one message adds one entry keyed by group and group sequence. A returning member reads forward from their own cursor in that room. The writer pays the same indexing cost as membership grows. The reader now needs a way to discover which rooms changed. A reconnecting client with 300 memberships can fetch a digest of the latest sequence in each room and request bodies only for the rooms it opens.

![One message body can feed a private inbox index or a shared group history](./assets-en/diagram-1.png)

## Crossing the threshold without leaving a hole

Consider a policy that uses inboxes up to 200 members. At 201, record a mode version and the sequence at which the shared timeline takes over. Specify exactly which path owns the boundary message. In a test, take a client offline at 199 members, add the next two, and send messages on both sides of the recorded position. The client should recover one ordered history through the transition.

For a busy shared timeline, cache the most recent 500 entries by group sequence. A lightweight notification carrying the group's latest sequence can go to members online and active in the last five minutes. Coalesce identical cache misses so that readers requesting the same range can share a database fetch. Apply each member's join and leave boundaries before returning history, including on a cache hit.

The threshold is a tuning decision. Compare inbox writes per send with actual history reads per active member. A quiet 201-person project and a 201-person live event can have very different costs on the same schema.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-15-when-a-group-chat-outgrows-the-per-user-inbox-cj5) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
