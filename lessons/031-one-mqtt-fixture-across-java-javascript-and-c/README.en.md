# One MQTT fixture across Java, JavaScript and C++

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![One MQTT fixture across Java, JavaScript and C++](./assets-en/cover-16x9.jpg)

Two legal MQTT DISCONNECT samples can carry the same reason code, 0x8E, while calling for different application messages. In the JavaScript test cases here, one sample also carries a device-limit property. The other has text describing session takeover. A client that converts the reason code alone into “too many devices” will mislabel the second case even though it decoded the packet correctly.

## Freeze the inputs and the expected interpretation

Start with these two synthetic samples and record the protocol version, transport wrapper, exact bytes and application expectations. Keep distinct assertions for the raw reason code, whether the optional property was present and the event exposed to the application. This preserves enough information to tell an MQTT parsing issue from a difference in how the SDK maps the result.

The existing JavaScript decoder tests give a baseline for that language. The Java gateway and C++ client have decode paths to exercise, but their existence supplies no compatibility result for these samples. Track unexecuted combinations explicitly when preparing a release report.

![Cross-language checks for packet boundaries, decoded fields and application outcomes](./assets-en/diagram-1.png)

## Read the same bytes before rotating writers

In the first pass, feed each fixed sample to all three readers. Record the decoder version, number of bytes consumed, any trailing bytes and the normalized fields. Follow the decoded packet through the local adapter to the application event. A client might preserve the property in the decoded object yet discard it while deciding what to show. Capturing both observations locates the disagreement.

In a second pass, rotate the producer as well. A Java producer read by C++ and a C++ producer read by Java occupy different cells in the matrix. Keep the carrier configuration fixed or record it as a separate dimension. Normalize only differences the contract permits, such as a generated correlation value in a separate PUBLISH fixture. For such a value, still require consistency wherever the same exchange references it.

## Report the first disagreement

If one reader consumes fewer bytes than expected, investigate framing first. If the length and reason code match but the application event differs, compare optional property decoding and the mapping rule. Report the failing field, the input and the exact producer-reader pair. A passing baseline in one SDK and a matrix of pending cells give a more accurate release decision than an undifferentiated “protocol compatible” label. The full three-language matrix remains an acceptance plan until those cells have run.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
