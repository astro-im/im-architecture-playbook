# Resuming an encrypted video at the right byte

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Resuming an encrypted video at the right byte](./assets-en/cover-16x9.jpg)

A 500 MB video upload loses its connection at 70 percent. The recipient later wants to seek halfway through the clip. With a single AES-GCM tag covering the whole object, even a successful HTTP range request leaves the player unable to authenticate the selected bytes on their own. Changing the unit of authentication gives the upload queue and the player a common unit of work.

![Authenticate chunks independently and resume missing ranges](./assets-en/diagram-1.png)

## Give each chunk an authenticated position

The example design divides an immutable source file into 4,194,304-byte plaintext chunks. Each chunk gets its own 16-byte authentication tag. Every full encrypted chunk therefore occupies 4,194,320 bytes. The last one can be shorter. With no extra headers in the object, chunk number two, counting from zero, starts at ciphertext byte 8,388,640.

The sender generates a fresh 32-byte file master key and a 32-byte salt. The example uses HKDF to derive a file encryption key and a seven-byte nonce prefix. The remaining five bytes of the nonce encode the chunk index and a final-chunk flag. Associated data binds the file identity, index and final flag. Authenticated file metadata supplies the expected length, so the receiver knows which index must carry that final flag. A missing tail means an incomplete download.

This layout relies on one source version per file key. Before resuming, confirm that the source still identifies the same immutable bytes. If the source changed, start a new upload with fresh key material. Reusing an index for edited plaintext under the same file key would break the nonce-uniqueness assumption.

## Separate an upload retry from an overwrite

Persist the upload ID, chunk geometry, protected file key material and completion bitmap. The store treats an identical retry for an accepted index as success and refuses conflicting content. Before publishing the immutable object, it checks the chunk count and total ciphertext length. Only then does the sender deliver the object reference, key material and original length through the encrypted conversation.

For playback, translate the requested plaintext offset to a chunk index. Fetch the corresponding ciphertext range, including the tag, and release bytes to the player only after authentication succeeds. Mark a downloaded chunk complete after its verified bytes are available for reuse. An interrupted-transfer test can cover three distinct outcomes in one run: an identical retry leaves the object intact, seeking retrieves the right authenticated chunk, and a missing final chunk keeps the file visibly incomplete.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-09-resuming-an-encrypted-video-at-the-right-byte-5f31) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
