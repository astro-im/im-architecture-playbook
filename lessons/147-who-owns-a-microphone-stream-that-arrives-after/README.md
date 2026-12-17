# Who owns a microphone stream that arrives after Leave?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Who owns a microphone stream that arrives after Leave?](./assets/cover-16x9.jpg)

A user asks to speak in room A. While the browser is waiting for microphone permission, they leave and enter room B. Now they click Allow. A check that merely asks “are we in a room?” returns true. Publishing the resulting track would attach a request made in A to an entirely different audience.

## Give every join its own lifetime

Associate the capture request with the specific room session that initiated it. A room ID alone can even be identical across two successive visits. When capture returns, ask whether that particular join is still active. Only a valid session with a usable track can proceed to publishing audio and registering the user as a speaker. A user who declines permission can stay connected as a listener.

Leaving has two cleanup paths. For tracks already attached, the ordinary exit releases vendor media resources and local capture, then clears membership in the community channel. For a pending browser request, there may be nothing to release yet. Its completion handler becomes responsible for disposing of whatever arrives after exit. A callback that only returns early leaves the microphone open even though the application skipped publishing.

![A microphone request completing after its room session ends](./assets/diagram-1.png)

## Return the resource to the adapter that understands it

Providers expose different capture objects. In the existing adapter tests an Agora track has a `close` operation. For a ZEGO stream, the adapter obtains its tracks and calls `stop`. Each operation should run on the capture returned to the stale request. The current room's active track may be perfectly healthy and belong to someone who deliberately turned the microphone back on.

Replace the microphone acquisition in a component test with a promise whose resolver the fixture retains. Start acquisition in A, complete Leave, join B, then resolve A's promise with a track that records disposal. Assert that the track was released, the adapter made no publish call for it, and no speaking-state update went to the channel. Run the same fixture with permission denied, then with a successful grant while the original session remains active. These orderings distinguish cleanup, listening and normal publication.

Web component and adapter tests cover late permission and exit. Real two-way audio using credentials for each of the three providers remains a separate integration check. A stopped fake track can establish ownership behavior without saying anything about what another participant actually heard.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
