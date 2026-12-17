# QR sign-in has two clients and one decision

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![QR sign-in has two clients and one decision](./assets-en/cover-16x9.jpg)

A browser displays a login code. A phone scans it just before expiry. By the time the user reads the confirmation screen, the browser tab has gone to sleep. When it wakes up, what can it safely show? The answer belongs in a short-lived server record. Neither device has seen enough of the exchange to decide on its own.

## Give the scan and the approval separate states

Create a random challenge and bind it to the initiating browser. The QR image carries the challenge reference. The server keeps the state and its expiry. An authenticated scan can move an unclaimed challenge from `INIT` to `SCANNED` and bind the scanning account. Make that a single conditional write. If two phones scan at once, exactly one gets the confirmation screen. Give the successful scanner a bounded window to read the browser and device details and decide whether this is the intended login.

Confirmation checks that the same account owns the scan and that the challenge is still live. Approval, cancellation and expiry are terminal decisions. A late callback must leave the winning decision intact. The browser can ask for the current state when it returns to the foreground, even if it missed the original change notification.

![QR login states and the boundary between anonymous and authenticated connections](./assets-en/diagram-1.png)

## Spend the approval once

Approval creates a short-lived exchange ticket for the initiating browser. Deliver the status over a small, dedicated login channel. A server-sent event stream is sufficient when all the browser needs is a status update. Scope each subscription to its own browser challenge, limit concurrent streams and give the stream a hard lifetime. This keeps login traffic from consuming the chat gateway's message queues and authenticated routing slots.

Close the status stream and exchange the ticket over HTTPS. Verify the browser binding and consume the ticket atomically. The new session can then establish its own authenticated messaging connection. If the exchange response gets lost, a second attempt with the same ticket must have a defined outcome. A fresh login challenge is a simple recovery path.

## Test at the decision boundaries

Race two scans, let a scanned code expire and try confirming from the other account. Then submit two exchanges for one approved challenge. Check the final record, the number of sessions issued and the cleanup of the anonymous stream. A screenshot of the happy-path success page can tell you none of those things.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-11-qr-sign-in-has-two-clients-and-one-decision-46bj) · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
