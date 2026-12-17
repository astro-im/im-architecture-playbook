# One reconnect bug, four chat SDKs

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![One reconnect bug, four chat SDKs](./assets-en/cover-16x9.jpg)

A user switches from Wi-Fi to mobile data. An unread badge stays one message ahead on Android. The iOS team has already fixed a similar report. Does the fix apply? If Swift and Kotlin each implement their own acknowledgments, retry queue and read cursor, answering that question means reconstructing two different histories. Add a browser with asynchronous storage and there is a third history to explain.

**TL;DR** Replay one offline send through every host adapter. The shared core should make the same decisions about identity, order and read position on each target.

A shared SDK earns its keep when a developer can express that failure once and replay it against every platform. Choosing C++ answers only part of the design question. The more consequential choice is which decisions the core gets to make.

## Put message semantics behind one boundary

Consider a message sent just as the connection drops. A durable send queue preserves the user's intent. A retry reuses the message identity, an acknowledgment settles the pending record, and an overlapping history response may contain the same message. The rule for reconciling those inputs belongs alongside the rules for advancing a cursor and calculating unread state. Put just the wire decoder in a shared library and each application still has to invent the rest.

A core can own these transitions while taking its socket, storage and scheduling facilities from its host. The application asks to send or load history and observes committed changes. It owns the keyboard, notifications and photo picker.

![How a shared core connects to platform bindings](./assets-en/diagram-1.png)

## Design the crossing for a page of history

| Host | Typical crossing | A question for the integration |
| --- | --- | --- |
| iOS or macOS | Objective-C++ or a Swift-facing wrapper | Which queue receives a completion? |
| Android | JNI | Can a page of messages cross in one buffer? |
| Flutter | Dart FFI over a C ABI | Who owns the returned memory? |
| Browser | WebAssembly with host adapters | Which browser socket and storage facilities are available? |

Five hundred history rows can mean one page transfer or thousands of field conversions. Measure that crossing separately from database time. The browser also has a download budget, so measure the compressed release binary with its actual dependencies. For native crashes, archive symbols that match each distributed library.

## Replay the disagreement

Queue messages offline in a test conversation, restore connectivity and open the same conversation on another device. Record message identities, ordering and read positions after synchronization. Run the same sequence through the browser storage adapter as well. Shared source gives you one place to correct a faulty transition. Each target still needs evidence that its storage, callbacks and shipped binding preserve that transition.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
