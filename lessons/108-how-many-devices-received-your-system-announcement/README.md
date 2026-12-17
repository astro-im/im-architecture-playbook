# How many devices received your system announcement?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![How many devices received your system announcement?](./assets/cover-16x9.jpg)

A broadcast job reports success for an offline user with two registered phones. How many handsets showed the announcement? In the generic batch push implementation, the service can count one successful user and create a local record using the first token. That result leaves the number of provider requests, accepted requests and displayed alerts unknown.

## Follow the changing units

The broadcast module owns the announcement and selects the audience by application and announcement scope. Its design looks up online status in bulk. Online recipients go to the connection layer for delivery. Offline recipients go to the push service, which owns device registrations and can select a route by platform and valid token. Broadcast history aggregates the two branches. A selected user can have several eligible devices or none, so simply dividing a local success count by the size of the audience can produce a convincing but uninterpretable percentage.

![Design considerations for batching an announcement and correlating its two delivery paths](./assets/diagram-1.png)

Give a test announcement an ID and target three accounts. Keep one online, leave another offline with two registered devices and give the third no valid registration. First record the three selected users and the connection-layer result. Next, list the devices eligible for offline delivery and the rows the generic batch operation actually writes. The provider adapter call on that path is still a placeholder. Leave the provider receipt empty when there was no call. A phone showing the announcement needs a further observation on that phone. This preserves the difference between zero eligible devices, a missing provider result and a handset that received a request but showed no banner.

## Protect chat latency during a broadcast

The routing diagram starts with a lookup of the target users. It supplies no measured audience-size limit. To choose a batch size, run ordinary conversations alongside a controlled broadcast. Measure chat acknowledgement latency, broadcast completion time and push backlog. Hold the audience constant while varying the number of recipients per page, the number of batches in flight and the provider rate limit, one at a time. Comparing those observations helps distinguish a slow presence lookup from a growing delivery queue.

For a retry policy, an invalid token should terminate that attempt with a recorded reason. A temporary channel failure can justify backoff. A checkpoint and a shared announcement ID can help a future worker resume or recognize repeated work across routes. Treat these as design choices to validate when the real delivery adapters are connected. Neither a local batch result nor a proposed recovery mechanism establishes how many phones displayed the announcement.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
