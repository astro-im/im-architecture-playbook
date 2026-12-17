# Change the RTC provider between the two credential requests

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Change the RTC provider between the two credential requests](./assets/cover-16x9.jpg)

A caller joins a media room through provider A. Before the recipient answers, an administrator changes the application's default to provider B. Both devices can receive individually valid credentials and still have no way to hear each other. The important design question is which configuration applies when the second participant asks to join.

## Separate a provider's definition from the application's choice

Consider SMS delivery first. A channel catalog describes each provider and the configuration fields it needs. The application chooses a channel and supplies its settings. Business code can request a verification message without learning each provider's template conventions. Preserve the chosen channel and the failure reason in the delivery result so that an operator can still trace a missing message.

In the design, an application without an explicit SMS choice falls back to the built-in channel selected by display order. That channel needs working configuration of its own. Compare an application using a legacy configuration with another explicitly selecting a new channel. Inspect the resolved type and template fields. After a provider accepts a request, check the delivery result separately. Default selection alone tells you nothing about whether a failed send is retried through another provider.

![SMS channel selection and RTC credential issuance](./assets/diagram-1.png)

## Put the change where it can split the call

For RTC, each participant requests a credential for their own identity. The server selects a provider, and the client loads the engine named by the returned `channel_type`. The call design proposes saving a snapshot of the provider at call creation. The credential design describes selecting the current configuration. A snapshot in a call record proves little unless the second issuance actually reads it.

Set two test applications to different providers. In the first, issue the caller's credential and join. Change that application's default, then let the recipient request a credential. Record the two channel types, compare room identities and listen in both directions. A fresh call tells you what the new default selects. A call in the second application checks whether the change leaked across tenants.

If a provider change is intended to take effect on the next call, each issuance for the current call must honor the same decision. The architecture documents identify the catalog, strategies and client adapters. Actual SMS delivery, an in-flight change and real media interoperability each require an observation from the provider path involved.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
