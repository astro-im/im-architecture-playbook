# Send “on my way” twice and compare the right bytes

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Send “on my way” twice and compare the right bytes](./assets-en/cover-16x9.jpg)

A browser and a native test client each send the text “on my way” to the same conversation. The test engineer compares the captured packets and marks the test red because the bytes differ. The captures may both be correct. The useful question is which fields must agree once the receiver has removed the carrier, decoded the MQTT packet and interpreted the business payload.

## Label the bytes at the capture point

The native client presents a TCP byte stream to the gateway's transport pipeline. Once that path has done its transport handling, the MQTT decoder reads the available application bytes. The browser reaches the WebSocket handler first. The handler adapts a binary frame's contents into bytes for the MQTT decoder. If you capture one client above that adapter and the other below it, your comparison includes an envelope only one trace contains.

Pick a trace point on either side of the browser adapter, then one after MQTT decoding on both paths. This lets you tell a missing binary payload from a packet that arrived intact and took the wrong business route.

![Carrier, MQTT envelope and Protobuf business payload](./assets-en/diagram-1.png)

## Check routing before checking text

At the MQTT boundary, compare the packet type and topic expected for the send operation. Observe the properties required by that route. A connection may allocate its own packet identifier when the selected QoS requires one. Likewise, each business invocation needs its own correlation value so the reply can find its caller. Treat these as scoped values in the trace. Requiring identical identifiers across independent sends would test a coincidence.

At the next boundary, the route selects the Protobuf message definition for the payload. Decode both messages and compare the intended recipient, conversation and text. If the same send route is selected but one text field is empty, check which schema the client used to encode the body and which schema the handler used to read it.

## Close the loop at two callers

Use distinct test requests and collect both business responses. Verify each callback completes for the request that initiated it. Then change only one client's text and repeat. The common handler should see that precise field change, while both routes still decode valid publications. This small variation makes a stronger end-to-end fixture than comparing complete frame dumps. Keep the carrier configuration and SDK versions with the fixture, so future changes in framing or protocol capabilities can be investigated at the correct layer.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
