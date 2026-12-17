# Finding the missing conversation in a 500-member group

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Finding the missing conversation in a 500-member group](./assets/cover-16x9.jpg)

A new member can open a group by following a link, yet see no entry for it in the chat list. Before tracing push delivery, check which record is missing. The group membership establishes that the person belongs there. A separate per-user conversation row gives the group a place in that person's list. Group creation can finish while some of those rows still await a write.

![Batching group conversation rows and delivering per-user list changes](./assets/diagram-1.png)

## Give retries a small, well-defined job

Take a group with 500 eligible members as a worked example. Deduplicate the target members, resolve their routes and group the work by destination service instance. Each instance can then persist a batch of user-to-group conversation relationships in one operation. The benefit over issuing one remote call per member comes from grouping work that already has the same destination.

Suppose one batch finishes late and its caller retries. The group identity and intended members tell the retry exactly which relationships to create. A database conflict on an existing relationship should leave the original row intact, including that user's preferences. There is also an opportunity to repair a missing row on an eligible read. Check current membership before doing so. A person who has since left the group should stay out even if an earlier request named them.

## Trace one member through to the sidebar

Count three things separately in a test fixture of 500 members. How many distinct members qualify? How many already have a stored conversation row? How many clients show the entry? If the first two counts differ by one, inspect the batch or repair for that user. If all rows exist and one client still lacks the entry, follow its list sync.

Each user has a `sync_seq` for changes to their conversation list. A client saves its new position after applying the changes durably. Review empty batches, removals and retries against that same rule. A message sequence belongs to the history of a particular conversation and cannot tell you whether a sidebar change reached one member.

To exercise both recovery paths, delay one batch, rerun it and count the rows again. Then compare a current member missing a row with someone who has left. These are checks derived from the batch design and list-sync contract. The 500-member example supplies a reproducible workload for those checks. Its size says nothing about creation latency on a particular deployment.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
