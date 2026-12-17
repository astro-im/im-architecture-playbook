# A SCRAM login still has work to do after the server says yes

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A SCRAM login still has work to do after the server says yes](./assets/cover-16x9.jpg)

The server's authentication log records success. The client stays in “authenticating” and refuses to send its first chat request. In a SCRAM-SHA-256 exchange, that can be exactly the right behavior. The server has checked the client's proof. The client still has to check the signature in the server's final message.

## Bind both proofs to one conversation

On the TCP and Protobuf login path described here, the client begins a fresh authentication exchange. The server returns its challenge and the parameters the client needs for this account. The client uses its local password-derived material and the exchange's authentication transcript to compute a proof. The password itself does not need to appear in the request payload.

The server verifies that proof for the current conversation. If verification succeeds, it returns the server signature. The client has enough information to calculate the expected signature and check it locally. Keep the exchange state scoped to this connection and attempt. A successful verification from an earlier connection cannot authorize a fresh socket after a network switch.

![SCRAM challenge, client proof and server signature verification](./assets/diagram-1.png)

## Define the event that admits messaging traffic

Give the client a distinct transition for successful server-signature verification. Only after that check and any remaining session setup should it declare readiness and release waiting requests. Logging the receipt of a success-shaped message measures network delivery. Logging the verification outcome measures the authentication condition the session actually relies on. Without the latter, a trace cannot explain why the gateway saw a success and the client kept its queue closed.

Transport protection has its own configuration and verification. SCRAM establishes evidence of knowledge of authentication material. It does not encrypt subsequent chat frames. Inspect the TLS path, certificate validation and where the protected connection terminates for the deployment being reviewed.

## Verify three ordinary outcomes

With a test account, record stage names, attempt ID, elapsed time and final session state for a successful login and an incorrect password. Separately exercise the client's server-verification failure branch with a controlled test fixture. Check that a failed verification leaves the session unavailable and that waiting callers receive the appropriate failure. These observations require no logged passwords, proofs or signature contents. Repeat for the client version and entry point you intend to ship, since one verified TCP login path cannot establish the behavior of every supported carrier.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
