# Which address should a chat gateway use behind a proxy?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Which address should a chat gateway use behind a proxy?](./assets-en/cover-16x9.jpg)

A per-IP connection limit works in staging. After traffic moves behind a reverse proxy, the first busy morning puts an entire office over quota. Look at the socket peer before changing the threshold. If most connections now arrive from the same proxy, the gateway may have put the whole service in one bucket.

## Follow the WebSocket handshake

In a deployment where Cloudflare accepts a browser connection and Caddy forwards the WebSocket upgrade, each component sees its own network peer. The HTTP handshake also carries the opportunity to convey the client address observed at the trusted edge. Before using that information, establish that the request reached the origin through the intended edge and that the gateway received it from an authorized proxy.

Have the trusted edge set the canonical address and define how each subsequent proxy preserves or replaces it. For a forwarded chain, start with the socket peer and walk back only through hops your configuration trusts. A value far to the left carries no authority merely because it looks like a public IP. Cover IPv4 and IPv6 in the trust configuration. The result usually identifies an egress address shared by an office, carrier or VPN. It makes a poor stand-in for account identity.

![Trusted address propagation on WebSocket and native TCP paths](./assets-en/diagram-1.png)

## Give the native TCP listener its own contract

A native messaging client sends binary frames. There is no HTTP upgrade in which to carry a forwarding header. On a backend connection from HAProxy, a dedicated listener can accept a PROXY protocol v2 preamble before passing the remaining bytes to the application protocol decoder. Restrict that listener to the expected load balancers and bound the time it can spend waiting for metadata. Both endpoints need to agree on the preamble. A mismatch can otherwise resemble an application framing failure.

## Compare two observations across each route

Use a controlled client with a known egress address. Record the socket peer, the derived client address and the listener type for its WebSocket handshake. Repeat over the native TCP route. Correlate the gateway events with the nearest proxy's own connection logs under your retention and access policies. The socket peer should match the last proxy. The derived address should agree with the trusted edge's observation. If only one transport fails, inspect its metadata contract before changing a rate limit shared by both.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-13-which-address-should-a-chat-gateway-use-behind-a-proxy-2bg0) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
