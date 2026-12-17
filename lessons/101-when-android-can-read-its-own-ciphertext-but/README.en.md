# When Android can read its own ciphertext but iOS cannot

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When Android can read its own ciphertext but iOS cannot](./assets-en/cover-16x9.jpg)

A Kotlin sender encrypts a message and immediately decrypts it in a unit test. A Swift recipient rejects the identical envelope. A local round trip only establishes that one adapter agrees with itself. AES-256-GCM defines an authenticated encryption operation. The application still has to specify how three runtimes represent its inputs and outputs.

![Wire payload and authenticated context across platform adapters](./assets-en/diagram-1.png)

## Account for every byte on the wire

One proposed layout starts with a one-byte version, followed by a 12-byte nonce, the ciphertext and a 16-byte authentication tag. A plaintext of 20 bytes produces a 49-byte application envelope. That length is a quick structural check before the recipient attempts to authenticate the message.

A Tink key configured with the TINK output prefix prepends another five bytes, one identifying the prefix type and four identifying the key. They serve key selection inside Tink. A receiver expecting the application's version and nonce would parse the wrong offsets. For this wire layout, configure the Tink adapter for RAW output and add the application version explicitly. A deployment that uses Tink throughout could instead adopt its keyset and prefix convention across all readers.

The native adapters still need attention. The Java cipher output in this example carries ciphertext and tag, with the IV supplied separately. CryptoKit's combined representation includes the nonce. The OpenSSL adapter handles the IV and tag separately. Make each adapter assemble the same outer layout exactly once.

## Agree on the hidden input

Authenticated associated data, or AAD, binds the envelope to a conversation, sender and message ID. Both sides must supply the same bytes. Equivalent JSON objects can serialize with different whitespace, field order or escaping. Even a delimiter-separated string becomes ambiguous when an identifier contains the delimiter.

The proposed encoding starts with a two-byte big-endian protocol version. Each identifier then contributes a four-byte big-endian byte count followed by its UTF-8 bytes, in the agreed order. An emoji in a test identifier makes it easy to catch an adapter that counts characters instead of bytes.

Share a golden vector across Kotlin, Swift and C++ with synthetic inputs, expected AAD bytes and a known envelope. Test that each adapter can open the same envelope, handles an empty body and rejects a mismatched conversation ID. Randomized production encryption will produce different nonces. A fixed nonce belongs only in an isolated vector with a dedicated test key. These checks establish agreement on the specified format for the cases exercised.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-08-when-android-can-read-its-own-ciphertext-but-ios-cannot-30ee) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
