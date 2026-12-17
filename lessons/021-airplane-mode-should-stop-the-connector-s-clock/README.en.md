# Airplane mode should stop the connector's clock

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Airplane mode should stop the connector's clock](./assets-en/cover-16x9.jpg)

Turn on airplane mode while a messaging app is backing off. Some apps keep trying to dial and spend a minute reporting the service unavailable. Others stop trying but leave the old retry timer asleep after Wi-Fi returns. Both cases can produce a credible “reconnecting” label. The lower-level connector's call count reveals what the device is actually doing.

## Close the gate when the host reports no network

The host observes platform network changes and passes availability to the SDK. When no interface is available, the connection coordinator can pause pending retry work and enter a waiting state. Keep the session's intent and target so recovery is possible. At the same time, preserve any explicit decision to log out, disconnect or honor a server-forced session end. An interface change should never create a new authentication intent.

To verify the pause, instrument the connector, begin a retry and then report the network unavailable. Advance a test clock beyond the original retry deadline. Check whether scheduled delays wake and whether any call crosses into the connector. The JS path can settle an ordinary offline `ensureConnection` request with a failed result. Inspect that result separately from whether the SDK performed a dial.

![Host network availability gates actual SDK connection attempts](./assets-en/diagram-1.png)

## Open the gate, then check the session

The JS integration has two host actions on recovery. First, `setSystemNetworkAvailable(true)` permits work again. Then the host calls `ensureConnection` when the current session should be checked. Run the first action alone and verify the dial count stays level. Add the second, and observe whether it joins existing work, checks an existing connection or starts a permitted connection attempt.

## Wi-Fi is one observation along the path

Use three device states to exercise the policy. Hold airplane mode long enough to cross several would-be retry deadlines. Restore connectivity on a route where the service is available and follow the handshake through to session readiness. Finally, join a working local network while the test service is unavailable. In the third case the gate is open, so ordinary connection failure classification and backoff still apply.

A trace with host event, gate transition, dial and handshake result gives each state an observable consequence. Recheck the ordering on real devices after suspension or power saving, where OS notifications and timers can arrive later than a deterministic test implies.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
