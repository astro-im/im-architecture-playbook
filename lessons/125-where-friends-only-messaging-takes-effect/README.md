# Where friends-only messaging takes effect

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Where friends-only messaging takes effect](./assets/cover-16x9.jpg)

Ava switches her direct-message setting to “friends only.” Chris, who is outside her contact list, still has a composer open from earlier that morning. Changing a button on Ava's screen cannot close every stale page that Chris might have open. The decisive moment comes when the message service receives his next send and consults Ava's current policy.

## Follow the recipient's setting to the send path

AstroIM persists the preference through the existing settings read and update operations. When a nonfriend sends a direct message, the service looks up the recipient's privacy setting through the existing service-to-service query. With friends-only enabled, it rejects the send. When everyone is allowed, the nonfriend's message goes to message requests. A friend continues to use the ordinary conversation. A sender seeing an enabled Send button supplies no evidence about which route accepted the message.

Use three test accounts with other restrictions disabled. Ava receives, Ben is her friend, and Chris is the nonfriend. Open both senders' pages, change Ava's setting, and leave the old pages open. Send distinctive benign text from both accounts. Record the send results, Ava's ordinary thread and her request inbox. Switch back to allowing everyone and repeat with fresh text, so an old request cannot be mistaken for a new delivery.

![Recipient privacy setting and the direct-message decision](./assets/diagram-1.png)

## Preserve the other three settings

The settings record also covers adding someone by account identifier, verification of friend requests and profile visibility to strangers. A client updating who can send messages must distinguish omission of those other fields from explicitly switching them off. Start with known values for all four. Change the message field on one device and read back the complete record on another. Then introduce a failed update in a test fixture. The first device should show the previously saved choice.

This feature has distinct implementation and acceptance boundaries. The four-field protocol, server enforcement and both SDK integrations reached the development branch. Web exposes the four controls. The mobile page in this change exposes the stranger-message switch. Cross-device acceptance in a real environment remains pending. A convincing result will pair a persisted read from another device with a real send and a read of the recipient's request inbox.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
