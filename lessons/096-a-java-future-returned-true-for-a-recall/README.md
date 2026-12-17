# A Java Future returned true for a recall that never left the client

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A Java Future returned true for a recall that never left the client](./assets/cover-16x9.jpg)

A message recall button reports success. Open the recipient's conversation again and the original message is still there. It is tempting to measure push latency immediately. In a reviewed version of AstroIM's Java client, the method checked that the user was logged in and immediately completed the Future with `true`. That branch submitted no recall request to the transport.

**TL;DR** Follow the original message ID from the outbound request to the service decision and the recipient's history. Each step needs its own observation.

## Find who produced the success value

An assertion on the Future can prove that the caller reached the logged-in branch. A test client that invokes the same method adds no independent evidence about delivery. The service already had a direct-message recall operation. A working operation on the server and a callable method on the client can still have a gap between them.

Put an observer at the outbound transport boundary in a controlled integration test. Record the operation, the number of requests and the original server message ID from a synthetic conversation. Zero requests followed by a successful Future identifies a local result. Once there is a real request, keep the service response as the next independent observation.

![Three observation points for a direct-message recall](./assets/diagram-1.png)

## Read the original record from the recipient

For this acceptance case, use a message sent by the requesting account, within the allowed recall window. The service checks identity and time against the original message. On success, look for the recalled marker on the record with the same server ID. The recipient should render a recalled-message placeholder. If a push is delayed, reopen history and inspect that persistent state. Removing a bubble on the sender alone leaves the recipient's experience unanswered.

Repeat with an unauthorized sender and an expired window. Inject an explicit service error in a controlled transport test and check that the Future preserves the failure. Keep group recall in its own case because it has a different service contract.

The Java change was taken out of scope in the recorded product decision. These steps describe the acceptance evidence a future implementation would need. The reviewed method completed locally. Naming that outcome gives an integrator a much clearer starting point than estimating how long the other device might need to catch up.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
