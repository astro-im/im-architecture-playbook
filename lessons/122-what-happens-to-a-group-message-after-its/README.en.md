# What happens to a group message after its author closes their account?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What happens to a group message after its author closes their account?](./assets-en/cover-16x9.jpg)

A member closes their account after posting in dozens of groups. A week-old message is also the subject of an open complaint. The former member, someone still in the group, and the reviewer assigned to the complaint each need an answer from support. Each person reads a different record. An anonymized avatar on one screen settles very little about the other two.

## Walk through the account lifecycle

In AstroIM's documented flow, a deletion request starts a seven-day cooling-off period during which the user can withdraw it. At expiry, the next step depends on whether the configured workflow requires approval. Preserve the request identifier, review state and execution outcome through retries. A job that repeats after an interruption needs to know which operations have already completed.

After deletion, check that login is blocked, profile and contact data are anonymized as specified, and the group service has processed the request for the member to leave. A delayed membership update can show up after the account service has already reported completion. Recording the group result alongside the account result makes that difference visible to support.

![Stages of an account deletion request and related records](./assets-en/diagram-1.png)

## Look up the same message from another seat

Before starting the test, have the departing member post harmless, distinctive text with a sample attachment. Record the group and message IDs. After deletion, have a remaining member reopen the conversation. Inspect the author label, body and whether the attachment opens. The documented anonymization step does not specify one retention outcome for all group history. Record the product's intended behavior for each item before marking the test as passed.

The complaint ticket can link to the message ID and retain authorized image or video evidence. In the version described, the ticket does not snapshot the message body. Have the assigned reviewer reopen the ticket and list what evidence remains accessible through that role. Seeing a message ID establishes a reference, without establishing that the original text remains available.

Run withdrawal once before testing expiry. Exercise both approval branches and repeat an execution step in a fixture. A consistent record across those attempts lets support answer all three people with the results they actually see.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
