# Where WebSocket and native TCP meet in a messaging gateway

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Where WebSocket and native TCP meet in a messaging gateway](./assets/cover-16x9.jpg)

A browser shows a successful WebSocket handshake. A native client on the same account can send messages. The browser still cannot send its first request. Saying “both clients use MQTT” tells you where the investigation might converge, but there are several browser-only steps before either client reaches the common decoder.

## Find the first comparable observation

On the native path, the TCP initializer presents bytes from the stream to the MQTT codec. On the browser path, the WebSocket initializer first establishes the WebSocket connection. Its adapter extracts the application bytes from binary frames and hands them to the MQTT decoder. A successful upgrade is a useful observation about the first stage. It leaves open the questions of whether valid MQTT bytes arrived and whether the messaging session authenticated.

For example, trace one ordinary PUBLISH from each client. The native trace should show a decoded packet after stream input. The browser trace should include an intervening binary-frame adaptation step. The first useful common observation is the decoder's output, where both traces can name the same packet type and business topic.

![Transport-specific initializers converge on MQTT decoding and business routing](./assets/diagram-1.png)

## Follow the request into the application

The gateway can now select the appropriate handler for connection control or publication. For a PUBLISH, the topic and associated metadata identify the applicable business route. Where that route specifies Protobuf, the business handler interprets the payload against its schema. Authentication, request routing and reply correlation retain their own conditions even when the two carriers converge on the same handler.

Give each client's test operation a distinct correlation ID. Follow it from the first valid decoded PUBLISH to the selected method and back to the originating caller. Compare the decoded topic, method and business outcome across the two traces. The framing and transport timestamps can legitimately differ.

## Narrow the incident before changing either client

If the browser stops at the upgrade, inspect its binary-frame adapter and the MQTT decoder's input. If it produces the same decoded packet as the native client, compare session readiness and the selected route next. Maintain separate measures for transport establishment, authenticated readiness and first successful request. Combining them would allow a browser that only completes the upgrade to look healthy.

Two different initializers establish the code-level architecture. Whether their traffic enters through one public port, multiple listeners or an upstream routing proxy is a deployment question that requires its own evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
