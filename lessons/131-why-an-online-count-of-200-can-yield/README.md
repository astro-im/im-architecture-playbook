# Why an online count of 200 can yield a roster of 195

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Why an online count of 200 can yield a roster of 195](./assets/cover-16x9.jpg)

A moderator reads “200 online” and counts 195 distinct people while paging through the roster. Before looking for five missing accounts, ask when the number was read, how long paging took and what a connection represents. The header and the roster describe a population that can change between any two reads.

## Count a person across their devices

In AstroIM's community design, the connection layer reports the first device becoming available and the last device leaving. A user's phone and laptop contribute one online identity. Disconnect the phone while the laptop remains connected and the person should stay in the set. Each community maintains its own Redis set of online users using these user-level changes.

A count can come from a five-second local cache. On a miss, the service reads the set cardinality with SCARD. Roster pages take another path. They use SSCAN on the unordered set, skip earlier entries for paging and intersect the candidates with the current community membership before returning them. If someone has just left the community, a page of ten candidates may produce nine members. As the set changes, a user may appear again on a later page.

![User-level presence, cached set cardinality and membership-filtered roster pages](./assets/diagram-1.png)

## Decide what freshness the reader needs

A live sidebar can tolerate entries moving while the moderator scrolls. A report that must reproduce a count and an ordered list at a particular instant needs a snapshot with an explicit time and ordering. Repeatedly loading the live roster cannot create that guarantee. During periodic reconciliation, a failed batch lookup of actual connection state should be skipped. Treating an unavailable batch as a successful lookup with zero online users would erase valid entries.

Ordinary groups have a separate proposal. It queries member presence in batches on demand, optionally with a short cache. If sampling is enabled and the configured size threshold is met, it estimates the total by dividing the number online in the sample by the sampling fraction. That estimate has different semantics from a community set's cardinality.

To exercise the community contract, bring a phone online, add a laptop for the same account, then disconnect each in turn. Allow for cache expiry when inspecting count changes. Have another person leave the community during pagination and confirm the membership filter. Document these as person-level community observations. The number of participants currently speaking in a voice room describes another population entirely.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
