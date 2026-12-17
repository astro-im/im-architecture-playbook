# Keeping a WebSocket gateway available during a reconnect surge

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Keeping a WebSocket gateway available during a reconnect surge](./assets-en/cover-16x9.jpg)

A gateway can run out of sockets while its message rate looks perfectly healthy. A user waiting for a handshake sends no chat messages, yet the gateway has already committed a file descriptor and may have allocated buffers, TLS state and a worker. At an illustrative 24 KB per connection, 100,000 connections account for roughly 2.4 GB before other service overhead. Capacity planning starts with the point at which each resource is allocated and the event that releases it.

## Give the handshake its own budget

An edge proxy such as HAProxy can count concurrent connections and new arrivals from each address. A single office may share one public address, so choose ordinary limits with an office reconnect in mind. When the gateway approaches saturation, tighten admission for *new* connections. Someone who already has an authenticated session should still be able to finish sending a message.

The HTTP upgrade has its own lifetime. The example Nginx configuration budgets five seconds for reading request headers and three seconds for connecting to an upstream. After the upgrade, clients sending heartbeats every 25–30 seconds need a different timeout. A 75-second upstream read timeout gives a healthy connection some tolerance, provided the heartbeat exchange produces traffic in the direction the proxy watches.

![WebSocket gateway admission and connection lifecycle](./assets-en/diagram-1.png)

## Pay for a session after authentication

The application can decline an upgrade when a node reaches 95% of its configured connection budget. For accepted upgrades, the example allows three seconds for the first authentication message. Only then does the gateway register the session and start its writer. Renew the read deadline on activity, bound each connection's message rate, and cap an incoming WebSocket message at 64 KiB. A photo upload can travel through object storage while chat carries the reference.

## Check whom the limits protect

Size the host's descriptor allowance and listen queues alongside the application budget. During a controlled reconnect of ordinary clients, record accepted sockets, completed authentications, open descriptors and established users' send latency. Include several devices behind a shared address. Verify that the old sessions continue receiving acknowledgements and that the new sessions eventually authenticate as capacity returns. A falling socket count alone could mean that the gateway has disconnected the very users it was meant to protect.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
