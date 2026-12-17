# What a socket close can tell you about a disconnect

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What a socket close can tell you about a disconnect](./assets-en/cover-16x9.jpg)

A reviewer taps Sign out and gets a “network disconnected” banner. A different user sees the same banner when a gateway's heartbeat timer expires. Both clients observed their transports close. Only one had an explicit user instruction to end the session. A single disconnect counter hides the difference and gives the reconnect scheduler too little information to act on.

## Record the first event each side actually saw

On the client, a sign-out action can be recorded before any attempt to send an MQTT DISCONNECT. The gateway may observe the protocol message, decide to release the session and then see its transport close callback. These events describe one connection ending. Associate them with a connection identifier and local event order so a delayed callback cannot accidentally land in a newly opened connection's history.

When the gateway owns the decision, it may record a heartbeat deadline, close initiation and resource release while the phone sees only end of stream. Pair those observations to explain why the gateway closed. If you only have the phone trace, “transport ended, initiator unknown” is an accurate finding. Even a server that tries to send a reason code may lose the connection before the client receives it.

![Disconnect evidence, unified cleanup and reconnect policy](./assets-en/diagram-1.png)

## Give teardown a single owner

A read timeout and a transport callback can arrive moments apart. Route both through a close path that records the first accepted trigger, releases connection resources once and records subsequent events as consequences. Count one ended connection. Retain whether a DISCONNECT was sent or observed, since a clean protocol exchange answers a different question from a local close decision.

Once cleanup has an owner, the session coordinator can apply policy. Explicit sign-out leaves the account closed until a subsequent user action. A transient interruption can permit recovery. A reconnect attempt is a decision made with the available evidence. Its presence cannot establish what caused the preceding failure.

## Compare three controlled timelines

Sign out normally, expire a gateway heartbeat under controlled conditions and briefly take a test device offline. For each case, line up the initiating action if known, observed MQTT packets, transport callbacks, cleanup count and decision about retry. The result should account for all three sessions, including any gaps in the evidence. That makes a “network disconnected” report actionable even when only one side witnessed the original event.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
