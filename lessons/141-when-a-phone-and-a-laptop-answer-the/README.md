# When a phone and a laptop answer the same call

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![When a phone and a laptop answer the same call](./assets/cover-16x9.jpg)

Put the same account on a phone and a laptop. Call it, wait until both screens ring and tap Answer on both. Each device has good local evidence that somebody picked up. To decide which action takes effect, both requests need to reach the same server-side call record.

## Decide once for the call

A new call enters `RINGING`, reserves the participants' busy state and alerts the recipient's online devices. Each alert carries the same call ID. An invitation to a user who is already busy takes the busy branch. An unanswered invitation can end through caller cancellation, recipient rejection or timeout. A delayed event from yesterday's call must carry its original ID all the way to the UI so it cannot dismiss today's invitation.

On an answer, the server enters the critical section for that call. It verifies the recipient and the current state, then records `ACTIVE` and the acceptance time. Whichever device makes the first successful transition wins. The other answer finds the state has already changed. The server distributes the committed result to the online devices on both sides, giving the other screen a reason to stop ringing.

![One incoming call and the first successful answer](./assets/diagram-1.png)

## Establish media after the answer

An accepted call allows each participant to request their own RTC credential. Issuance checks the application, user, target room and active call state. A successful answer can therefore coexist with a failed provider join. Record the join result on each side and check whether media passes in both directions. Reading “connected” on two screens is a test of the screens.

Repeat the two-device experiment with three orderings. Let the laptop win while the phone is still ringing. Submit caller cancellation before acceptance, then reverse that order. For each run, inspect the final server state, the losing device's alert and the busy reservation when the call reaches a terminal state. Reconnect one device and check its pending-call query against that same record.

The design includes an “answered on another device” indication. The exact rendering needs a two-device integration check. Web tests with synthetic media cover a narrower path than a real phone-to-browser call, and Flutter currently integrates TRTC for direct calls. Other Flutter media providers and physical-device interoperability remain open verification work.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
