# Giving a phone and a desktop one shared operation quota

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Giving a phone and a desktop one shared operation quota](./assets-en/cover-16x9.jpg)

A user edits a conversation from a phone and a desktop. The phone is connected to gateway A and the desktop to gateway B. If each gateway keeps its own allowance, the amount of work the account can do changes with the placement of its connections. From the user's perspective it is one account performing one operation in one application.

## Write down the identity of an allowance

Decide which dimensions belong in the rule. In this case the application, user and type of operation identify the intended scope. Reconnecting on another device preserves that business identity. An unrelated action in the same application or the same user identifier in another application may have its own rule. Spell out those boundaries before interpreting a denial as evidence of cross-tenant interference.

![Two gateways checking one application, user and operation quota](./assets-en/diagram-1.png)

Both instances must apply the same rule to the same scope in the shared Redis-backed limiter. Splitting the decision into an application-side read and a later increment opens a race. If one unit remains, two threads might see the same remainder and both act on it. Keeping the shared admission decision together gives concurrent calls a common account of what has been spent. Connection identifiers remain useful for diagnosis without becoming part of the business quota.

## Reconcile the two gateways' records

Set a small allowance on an isolated test application. Use one synthetic account on two test entry points and issue a few concurrent ordinary actions of the same type within the configured accounting interval. Count accepted operations across both gateways. Compare that combined count with the configured allowance and inspect the individual outcomes. One gateway can legitimately admit more than the other.

Repeat with a distinct application on one side and, separately, with a distinct action type. Write down the expected scope before each run. The resulting totals should be explainable by those rules. Record attempted actions, policy denials and errors from the limiter separately. A storage timeout is an infrastructure outcome. Check that its handling matches the deployment's configured failure policy.

Regression coverage establishes that the frequency check uses the shared component. A two-gateway test in the intended environment verifies what unit tests cannot see, including whether both processes actually reach the intended backing service with compatible settings.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
