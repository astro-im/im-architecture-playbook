# Why a platform administrator could sign in but could not list communities

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why a platform administrator could sign in but could not list communities](./assets-en/cover-16x9.jpg)

An administrator opened the management console, selected the community list and received a message that the permission rule had not been configured. The account had already passed platform authentication. Granting it a role in one community would have been a peculiar remedy for someone whose job was to discover which communities existed in the first place.

## Follow the request to the component that understands it

In AstroIM the management console calls a platform service to query communities. The member-facing client takes another route. An entry actor receives a request and dispatches it to the worker responsible for the business operation. A worker handling member governance can identify the community, the member and the requested action, then evaluate the appropriate community role.

A shared guard intercepted both routes. Its list of recognized operations described particular member workers. When the guard examined a platform list call or an entry actor before dispatch, it found no matching member operation and returned a configuration error. The legitimate request stopped before the component equipped to decide it could run. Adding more role assignments to the administrator would leave the lookup unchanged.

![Platform list and member worker routes through their authorization checks](./assets-en/diagram-1.png)

## Give every operation an identifiable owner

The change scoped the member guard to the operations it actually owns. For other calls, control returns to normal dispatch, where the existing identity and business checks for that entry point still apply. For a registered member governance action, the worker continues to enforce its role requirement. The design depends on being able to identify an enforcement point on each route. During review, trace a request beyond the shared component and name the check that takes responsibility for it.

Two accounts give a compact regression fixture. Use an authorized platform administrator to request the community list and record the actual business response. Use an ordinary community member to attempt an administrator-only governance action and record the expected permission denial. Confirm that a registered action still reaches the guard, and keep the entry point and deciding component alongside each result. That last detail distinguishes an intentional denial from a call that simply failed earlier in dispatch.

Forty server module checks passed on the development branch containing the fix. The management list still required a runtime check after restarting the affected module with the new version. A green module run and a successful list request from the restarted service answer two different release questions.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
