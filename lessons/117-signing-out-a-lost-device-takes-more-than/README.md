# Signing out a lost device takes more than rotating a password

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Signing out a lost device takes more than rotating a password](./assets/cover-16x9.jpg)

Someone loses a tablet and removes it from their account using their phone. A successful test has three observable outcomes. The tablet can no longer read history, its open chat connection closes, and its lock screen stops receiving message previews. Each outcome belongs to a different service.

## Pick the scope before invalidating credentials

For an account-wide reset, the proposed design increments an account's `token_version` and revokes its refresh tokens. An access token carries the version in effect when it was issued. The API gateway verifies the signature, then compares that version with current account state. An older version is refused even if the token still has time left. The example uses access tokens lasting 15–30 minutes and refresh tokens scoped to individual devices.

Removing only the tablet calls for a narrower operation. Revoke its refresh token and temporarily deny its device or token identifier for the maximum remaining access-token lifetime. This preserves the user's authorized phone session and bounds how long the denial record needs to survive. The reconnect handshake must consult the same decision as a fresh API request.

![Credential revocation, socket closure and push registration cleanup](./assets/diagram-1.png)

## Reach connections that already exist

A WebSocket that passed its handshake yesterday may still be carrying traffic. After recording the revocation, publish a targeted event to all gateway nodes. Each node looks up its local connections for the specified account and device, sends a sign-out notice and closes the matching sockets itself. The client can then clear stored credentials and return to the sign-in screen.

A gateway can miss a transient broadcast. As a fallback, the design checks account versions for live sessions every two 30-second heartbeats. A device-specific revocation also needs its own denial state checked if the account version stayed unchanged. Measure the time to closure on both the ordinary and recovery paths before committing to a response-time target.

## Follow one notification all the way out

Remove the tablet's push registration so new previews stop reaching it through APNs or FCM. In a test account, keep both devices online, remove the tablet, and send a benign message from a contact. Verify that the tablet loses its socket, receives no new preview and cannot refresh or reconnect. Then read history on the authorized phone. That last read catches accidental account-wide revocation in a device-only workflow.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
