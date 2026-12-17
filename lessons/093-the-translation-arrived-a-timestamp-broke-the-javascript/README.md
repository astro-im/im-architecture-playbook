# The translation arrived. A timestamp broke the JavaScript result.

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The translation arrived. A timestamp broke the JavaScript result.](./assets/cover-16x9.jpg)

A user asks for a translation and the chat bubble says the request failed. The server has already returned the translated text. The most useful word in the client error is *unsigned*, which seems to have nothing to do with language. It belongs to the object representing the timestamp that travelled beside the translation.

**TL;DR** Run the mapper against an actual decoded Long. A plain number in a test fixture hides the missing receiver that made this optional field break the response.

## Follow the value past the decoder

The response contains `translatedText` and may contain `translateTime`, an int64 timestamp. In this SDK's protocol runtime, decoding that field can produce a Long object. The public JavaScript result exposes a millisecond value, so the mapping step calls a conversion method before returning the result to the view.

The old mapping extracted the method and called it on its own. The following JavaScript calls differ in the receiver the method can access.

```js
const convert = value.toNumber
convert()           // The receiver is missing.
value.toNumber()    // The method can read value.unsigned.
```

The detached call loses the receiver used inside the method. It throws while the mapper is assembling the result, so the caller never gets the text it was about to display. Changing the bubble to parse protocol objects would spread this protocol detail into every view that wants a translation.

![Tracing the translation response through the JavaScript mapper](./assets/diagram-1.png)

## A mock can erase the bug

Build a response with translated text and a known millisecond timestamp, encode and decode it with the protocol runtime shipped in the dependency, then run the product mapper. Assert the original text and time. Supplying a JavaScript number directly in a fake response bypasses the object branch that failed. A fake containing only the text sidesteps the conversion completely.

Also cover an absent optional time, a service rejection and a transport error. The first case should still yield a translation. Keep the latter cases on their corresponding failure paths. Check configuration timestamps such as `syncTime`, `createTime` and `updateTime` where the same conversion applies. Converting a safely representable millisecond timestamp to a number does not establish a representation for arbitrary 64-bit IDs.

The SDK revision and Web dependency update were recorded. To check the integrated browser build, restart with the resolved dependency, request a translation on a nonempty message and observe the intended bubble. That checks the mapped result in the integrated application. Assessing translation quality requires different evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
