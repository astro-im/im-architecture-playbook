# A heartbeat that can tell when a mobile chat session has gone quiet

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A heartbeat that can tell when a mobile chat session has gone quiet](./assets/cover-16x9.jpg)

A phone can have signal bars, an open socket and a chat screen that hasn't received a message in five minutes. A gateway behind a terminating proxy may even have successful TCP keepalive probes during that entire interval. Those probes cover the TCP connection to the proxy. The path through to the handset and the scheduling of the chat process are separate questions.

## Put a round trip through the application

On an idle connection, send a small application PING with a sequence number. Have the far-end application return a PONG carrying the same number. Record when the probe left and when its matching answer arrived. A PONG accepted for the current connection says something precise about that round trip. After a network handoff, a delayed answer for the retired socket should never clear the new socket's pending probe.

Ordinary traffic can postpone an idle probe. This matters during an active conversation, when waking the radio just to send another packet buys little. Keep the idle timer separate from the deadline for an outstanding probe. A successful local write says the local stack accepted bytes. If writes continue while the return path goes quiet, the client still needs evidence from the far end.

![Mobile heartbeat exchange and gateway cleanup](./assets/diagram-1.png)

## Make both sides able to retire a connection

A foreground policy might probe after 30 seconds of quiet and allow ten seconds for the response. Treat those values as inputs to test on your devices and networks. A busy handset can miss a short deadline even with a working route. On expiry, retire the suspect connection and let the reconnect coordinator decide when to dial again. Background execution and push notification policies may change the appropriate strategy entirely.

The gateway has its own cleanup problem if the client disappears silently. A read deadline extended by valid incoming frames lets the gateway release its resources. When removing the online route, compare its current connection ID with the ID being removed. The user may already have reconnected elsewhere.

## Read the trace of a silent handoff

Exercise an idle handoff while the client and gateway record probe sequence, connection ID, timer expiry and route removal. Delay the old connection's cleanup until after the new connection registers. The expected result is one retired socket, a routable replacement and no stale PONG credited to it. Repeat during active messaging and count probes to see how much idle traffic the policy actually eliminates.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-12-a-heartbeat-that-can-tell-when-a-mobile-chat-session-has-gone-quiet-3358) · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
