# A TCP read can end halfway through the length field

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A TCP read can end halfway through the length field](./assets-en/cover-16x9.jpg)

Suppose a chat gateway receives a few bytes of a PUBLISH in one read. The next read contains the rest of that packet and the beginning of another. Nothing unusual has happened to the network. TCP preserves the order of the bytes, and the messaging protocol supplies the packet boundaries. An incremental decoder needs enough state to bridge the gap between those two contracts.

## Count the MQTT header correctly

The first byte of an MQTT packet describes the control packet type and flags. Next comes Remaining Length, a variable-length integer counting the variable header and payload. It excludes both the first byte and the bytes used to encode Remaining Length itself. To know the total packet size, add all three quantities. If the length encoding is incomplete, the decoder cannot yet know where the packet ends.

For a valid example with Remaining Length 130, the encoded length occupies two bytes, so the full packet occupies 133. Split the input immediately after the first length byte. A receiving buffer can retain that prefix and wait. Once the length is complete, the receiver still needs the declared number of following bytes before handing a whole packet to the next stage.

![Incremental MQTT framing and the separate discovery TCP length prefix](./assets-en/diagram-1.png)

## Return the unconsumed suffix to the decoder

The C++ packet parser in this path starts with zero consumed bytes and reports one complete packet on success. Its caller can advance by the consumed count and try the remaining suffix. If that suffix contains a partial second packet, keep the bytes for the next read. If it contains a complete packet, emit the second object without waiting for another socket notification.

Use two ordinary publications with distinguishable business IDs. Split the first inside the length field, then split it inside the body. Finally combine its tail with all of the next publication. At each step check available bytes, consumed bytes and emitted IDs. The output sequence should remain identical for all three layouts.

## Choose the decoder by entry point

Endpoint discovery over short-lived TCP has a different contract in this system. A four-byte big-endian prefix declares the size of its Protobuf body. The WebSocket discovery variant relies on message boundaries and omits that prefix. Mark the transport and application protocol on every framing fixture. Otherwise a perfectly valid discovery message submitted to a chat decoder can send a debugging session looking for packet loss that never occurred.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
