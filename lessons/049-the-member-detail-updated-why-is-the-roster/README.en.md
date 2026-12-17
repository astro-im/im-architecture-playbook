# The Member Detail Updated. Why Is the Roster Still Stale?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The Member Detail Updated. Why Is the Roster Still Stale?](./assets-en/cover-16x9.jpg)

Change member U's role in community S from member to administrator. Read the details page and the new role appears. Open the roster on another node and U is still listed as a member. Before inspecting a time-to-live setting, write down which queries could return that role and which objects those queries read.

## Start with the operation that committed

AstroIM's cache guidance places invalidation after a successful database change. For a role update, the examples cover the individual member entry and the community's member collection. Use the tenant, community, member identity and changed version to trace that specific operation. U can belong to multiple communities. A role update in S should affect the objects that include U's role in S.

Adding U to a community has a different dependency. A query listing the communities U belongs to can now return another item. An ordinary role edit only affects that list if the list stores the role or uses it to compute membership in the result. To find the relevant keys, inspect what each reader returns and how it produces the result.

![Read dependencies, post-commit invalidation and downstream index work](./assets-en/diagram-1.png)

## Give both readers something stale to serve

Warm U's details on process A and the community roster on process B. Commit the role change, record the commit time, then repeat exactly those two reads. For each response record the hit layer, tenant, object and role value. A correct read from A alongside an old result from B narrows the investigation. Check whether the shared roster entry was invalidated and whether B retained a process-local copy. Waiting for expiry before the first observation would hide that interval.

Also arrange a repository update that fails in an isolated test. Inspect subsequent notifications for a version that the database never committed. The expected role remains the previous one, so an event claiming the new role describes a write that never took effect.

## Check the index at its own endpoint

A module might maintain a separate index for role-filtered searches. Evicting the roster cache can make the next roster read reload from the database. It tells you nothing about which change the index builder has consumed. If such an index is present, trace its input position and query its result for U. Record the first correct detail, roster and indexed search separately. Those three times show where a stale view survived and which component finally replaced it.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
