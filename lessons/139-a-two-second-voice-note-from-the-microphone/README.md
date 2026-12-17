# A two-second voice note from the microphone to the other phone

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A two-second voice note from the microphone to the other phone](./assets/cover-16x9.jpg)

A voice bubble appears on the sender's screen as soon as they release the record button. The recipient taps it and hears nothing. Three observations would narrow the search considerably. What did the browser actually record? Did object storage receive the recording? Which message did the chat service accept?

## Carry the recording format through the protocol

AstroIM's voice message design prefers AAC audio in an M4A container. Web clients select a format their MediaRecorder supports and may fall back to Opus. The sender needs to report the MIME type of the recording it produced. A decoder on another device has little to learn from a filename that ends in .m4a if the recorder actually produced a different format.

Consider a two-second sample. The audio URL keeps its original protocol field number, 3. Field 6 carries `duration_ms` with a value of 2000. Field 7 carries the MIME type, and field 8 can carry a waveform. Retired fields 1 and 2 stay reserved. Keep an old message in the compatibility fixtures too. A missing waveform should be easy to spot, but a missing duration needs a deliberate display rule even when the audio still plays.

![Recording, object upload and message delivery](./assets/diagram-1.png)

## Locate the failure before offering a retry

The file service prepares a direct upload. Once object storage confirms the upload, the sender submits the reference and duration in an IM message. Disconnect during upload and the sender has a local recording it can offer to retry. Disconnect while waiting for the message acknowledgement and the server might already have committed the message. Check its status before submitting again. Otherwise the recipient may get two bubbles for one recording.

On receipt, download on demand. If the listener taps a second note, stop playback of the first. Listen again after reconnecting to exercise the cache. For recording boundaries, try cancelling, releasing before one second and exceeding the configured limit by one millisecond. Count uploads and message submissions, check the server's duration validation, and inspect the microphone after cancellation.

Web recording and submission have targeted tests. The Flutter device build still needs the recording plugin and updated native library. A convincing interoperability check sends real recordings both ways, including one from a browser without audio/mp4 support, and listens on the receiving device.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
