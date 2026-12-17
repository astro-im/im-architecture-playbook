# Three requests share an MQTT topic. Which caller owns the next reply?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Three requests share an MQTT topic. Which caller owns the next reply?](./assets/cover-16x9.jpg)

An inbox, a profile drawer and a background refresh all request the same kind of record. Three requests go out on the same MQTT topic. The second one finishes first. A server notification arrives next, followed by a business error for the first request. A callback queue indexed only by topic will deliver believable data to the wrong screen.

## Register the waiting caller before writing

The topic describes a route or operation. The application correlation field, `c_id` in this protocol, identifies an individual invocation of that operation. The JS send coordinator gives each request a distinct value and registers the callback before handing bytes to the transport. That ordering matters even in tests. A local test transport can deliver a reply from inside the write call, before the sending function returns.

Keep that application identifier separate from an MQTT Packet Identifier, which belongs to a transport exchange, and from a tracing field used to follow server-side work. Each is useful in an incident. Only the business correlation value ties the result to the pending application call under this protocol.

![Correlated replies, pushed events and business errors on one topic family](./assets/diagram-1.png)

## Watch the set of pending calls change

Give the calls synthetic identifiers A, B and C. First deliver B's successful reply. Its callback receives the decoded result, leaving A and C pending. Next inject a normal server-initiated notification. It goes to the event listener. The pending set remains A and C, even if a screen happens to be interested in both the notification and the outstanding query.

Now return the business error for A. This protocol identifies the error variant with a topic suffix and uses the error schema for the body. The response still carries A's correlation value, which selects A's failure callback. Finally deliver C's success. The pending registry should now be empty and the independent event listener should have run exactly once.

## Keep testing after the registry empties

Advance the clock past the original deadlines and verify the completed calls stay settled. Let one call time out in a second run, then deliver its reply after cleanup. Record how the late response is classified and check for any new callback invocation. Repeat across an account change if the registry is session-scoped. A useful trace shows the event kind, correlation value when applicable, pending count and destination callback. Arrival order can then vary without changing the result each caller sees.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
