# A fast DNS answer can still lose the endpoint race

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A fast DNS answer can still lose the endpoint race](./assets-en/cover-16x9.jpg)

Imagine a phone switching networks as its chat app starts. At 40 ms, source A supplies an IP address for the endpoint discovery service. At 180 ms, source B supplies a usable list of messaging gateways. Cancel B as soon as A answers and the client will be left waiting for A to complete a second operation. The two elapsed times mark different events.

## Define what the connector can consume

AstroIM's discovery service can return an endpoint snapshot over HTTP, short-lived TCP or WebSocket subscriptions. Each snapshot describes available gateways and carries update and expiry information. The connector needs a valid snapshot with at least one usable entry. It cannot start that same operation with the address of a discovery service alone.

A proposed client extension adds a race participant for each configured HTTPDNS domain. That participant first looks up A or AAAA records, then uses a returned address to reach the HTTP subscription. The existing subscription endpoints and the proposed resolver work are at different stages of implementation. The timing example illustrates an acceptance test for the extension.

![Address lookup, endpoint subscriptions and snapshot selection](./assets-en/diagram-1.png)

## Race until a snapshot passes its checks

Give each source its own attempt record and track at least two moments, address resolution and subscription completion. On a returned snapshot, check that the client can decode and decrypt it as required, that its validity window is open and that it contains an eligible gateway. In the example, B can win at 180 ms while A still waits for its subscription response. The winner installs a coherent snapshot, then releases outstanding attempts. A late response should have no opportunity to overwrite the winner for this discovery run.

## Put the cache on the same timeline

Run the example once on a cold start and once with a previously accepted snapshot. Record the cached snapshot's update and expiry times alongside the selected source. If every live source stalls, a still-valid cache offers a different recovery opportunity from a cache that expired a moment ago. Exercise that boundary using a controlled clock and check the fallback policy of the client build under test.

A useful startup trace ends with the snapshot selected, the number of eligible entries and the outcome of the subsequent gateway connection. That last step can fail independently. Keeping it visible makes it possible to distinguish a slow resolver, a bad snapshot and a slow gateway handshake.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
