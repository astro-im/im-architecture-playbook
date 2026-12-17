# What an offline license can tell a self-hosted service

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What an offline license can tell a self-hosted service](./assets-en/cover-16x9.jpg)

An installer arrives at a customer site with a release package and a valid license file. The service starts. An operator opens a feature that the customer did not buy. What should happen? The software needs to answer two different questions locally. Did the issuer sign these terms, and do those terms authorize this particular operation?

## Carry the terms into the installation

In AstroIM's license design, the issuer holds the private signing key. The installation receives a public verification key and a signed snapshot containing customer identity, the term, and any applicable features and limits. That makes a local decision possible on a disconnected network. If the commercial team later changes what a named package includes, the installed copy still describes what was issued at the time.

Suppose a package includes clustering and a connection allowance. A single package label is convenient on a quote. Software needs separate answers for opening a cluster feature and admitting another connection. A signature check can establish the origin and integrity of the snapshot. A service handling a request must still interpret the applicable feature or limit and decide what to do.

![Offline issuance, local signature verification and enforcement of service entitlements](./assets-en/diagram-1.png)

## Locate the service that owns the decision

The documented v2 management release includes signature verification, selected feature gates and a preliminary total-user check. Concurrent limits for creating or joining groups are listed as subsequent work. This matters when two requests compete for the final available place. Both can see the same count in a preliminary check. The component committing the membership change has to coordinate the decision and the write to enforce that limit.

Bytecode protection adds to the effort of analyzing the distribution. It answers a separate question from whether a particular server operation enforces a purchased allowance. For handover, identify each protected operation and the release in which its check actually runs.

## Rehearse a renewal without changing the program

Use two valid test licenses with different entitlements against the same release. Select a feature that already has a service-side gate. Observe an allowed action, a denial for the missing feature and the result at an implemented limit. Then exercise expiry and replace the license through the agreed offline process. Record which version the service loaded, when it took effect and how the operator can distinguish expiry from a missing entitlement.

An offline installation cannot learn about a later contract change until updated information reaches it. An explicit renewal handoff, an agreed response to clock discrepancies and a local verification receipt give the customer a workable procedure even when the site stays disconnected.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
