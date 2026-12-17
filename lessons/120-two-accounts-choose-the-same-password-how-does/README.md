# Two accounts choose the same password. How does sign-in find the right hash?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Two accounts choose the same password. How does sign-in find the right hash?](./assets/cover-16x9.jpg)

Create two test accounts and give them the same password. With a fresh random salt for each account, their stored password records will ordinarily differ. Login still works because the account identifier selects the record before the password verifier runs. Searching for a digest computed from the incoming password would reverse that order and lose the salt and parameters needed to verify it.

## Follow the verifier through the service

AstroIM's documented storage path uses Argon2id and a separately held site secret, often called a pepper. Registration generates an independent salt for each account. The password record carries the salt and hashing parameters needed to reproduce the check. At sign-in, the authentication service loads that record and uses the configured site secret as part of verification. Every instance serving the same accounts needs consistent access to that secret. A login that succeeds on one instance and fails on another warrants checking configuration before asking the user to reset a password.

The work and memory cost of a single verification are deliberate design choices. Bound the workers available for that work and measure normal peak sign-ins on representative hardware. Track queue time alongside computation time and memory. A fast verification once a request reaches a worker tells you little about the experience of the people waiting for one.

![Password storage and device-review design options](./assets/diagram-1.png)

The diagram includes upgrading on sign-in as a migration option. That option would require explicit support for the old format. The implementation described here uses a single verification scheme.

## Ask the next two questions separately

A correct password identifies a successful credential check. Device policy then determines whether the particular sign-in needs confirmation, potentially from a previously authorized device. Finally, session policy determines what access is granted. Test a known device with correct and incorrect input, then try a new device with correct input. Capture the challenge, the confirmation outcome and whether the client can actually establish a session.

Repeat registration, password change and sign-in across service instances. Audit records should connect the actions through a pseudonymous account reference, timestamp, event type and outcome. Inspect those records for accidental inclusion of the input, encoded hash or site secret. The password-storage design omits a dual-algorithm compatibility layer. A deployment with legacy digests needs a separate migration exercise with representative old accounts and a defined success condition.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
