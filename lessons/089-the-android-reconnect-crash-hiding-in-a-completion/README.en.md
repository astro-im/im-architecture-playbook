# The Android reconnect crash hiding in a completion callback

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The Android reconnect crash hiding in a completion callback](./assets-en/cover-16x9.jpg)

After an Android client lost its connection, a native thread exhausted its stack. The symbolicated trace showed adjacent frames returning to the same function object. A network transition had triggered the failure, but the repeated frames pointed more precisely to the code responsible for announcing that a connection attempt had finished.

**TL;DR** Move a one-shot completion out of its slot under the lock, then let it run after unlocking. A callback can register its successor safely.

## One callback slot had two jobs

The native SDK used an internal function to handle the protocol's connection acknowledgment. That acknowledgment advances the handshake. A separate completion belongs to whoever asked for a connection and expects one final result. In the affected implementation, the internal function had been copied into the caller's completion slot. On failure, dispatch picked up that function and entered its own completion path again. Each trip consumed another stack frame.

Matching the debug symbols to the library's build matters here. A list of raw addresses, or a trace symbolicated against a nearby revision, offers a much weaker basis for deciding which callback owns the next call.

![Ownership handoff for a one-shot connection callback](./assets-en/diagram-1.png)

## Empty the slot before running user code

The fix put protocol acknowledgment handling in a member function. When an attempt finishes, the SDK takes the pending caller completion out of its slot while holding the lock. It releases the lock and only then invokes the function. At that point the slot is already free. A failure delivers its original error once. A successful connection waits for the secure handshake to finish before delivering success.

The order matters when user code starts another connection inside the first callback. Clearing the slot on return from the first callback would erase the second registration. Running the callback under the lock would also allow user code to reenter the object while the lock is held. Merely moving the invocation onto a different thread leaves the ownership problem intact.

## Make the second callback observable

Have the first completion register a second one. Check that the first executes once, the second remains available, and duplicate notifications cannot settle a completed attempt again. The investigation recorded 445 passing checks in each of the regular and AddressSanitizer host runs, with targeted coverage for reentry and 10,000 subsequent notifications. Android acceptance still involves packaging the rebuilt native library, installing it and repeating the original network switch on a phone. That last run connects the host regression to the binary the user actually loads.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
