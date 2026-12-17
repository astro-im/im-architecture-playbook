# Three IDs behind a friend request

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Three IDs behind a friend request](./assets-en/cover-16x9.jpg)

A friend request comes in on a phone and a laptop. The recipient opens the notification on the phone, accepts the request on the laptop, then taps the original notification again. Which button should the phone show? Reading the notification changed a bell entry. Accepting the request changed a contact relationship. The old alert can link those events without owning either decision.

## Recover the current action

In the current AstroIM downlink specification, the APP service stores the system notification and supplies it through the L1 notification channel. The CONTACT service can send the request object to an online contacts screen through `CONTACT/s_friendRequest` on L2. Earlier design notes discussed a CHAT notification topic. Clients following the current specification use APP's common envelope for the notification center.

The notification event ID lets the inbox merge a live alert with the same stored alert fetched later. The request ID carried by that alert lets the client ask CONTACT what actions remain available. After the laptop accepts, opening the phone's old notification should show that result. A user can also delete the notification while the request remains pending. Preserve business identifiers as strings across the SDK and UI. A fictional identifier just above JavaScript's safe integer range is a useful test case. Compare the lookup argument with the original string digit for digit.

![Joining the notification and contacts views through the friend request ID](./assets-en/diagram-1.png)

## When the request doesn't exist yet

Before creating a friend request, the service has to resolve the target user. Suppose that lookup fails because its destination is unavailable. At this point there is no request ID to look up. The SDK has a pending call indexed by a third identifier, the client correlation ID from the original RPC. The error response needs to carry that value so the SDK can settle the waiting call. A newly generated server trace ID might locate the failure in logs while the user's submit button keeps spinning until timeout.

Two tests exercise different boundaries. In the first, open a request notification without accepting, confirm it is still pending, then accept on the other device and reopen the same alert. In the second, stub the lookup to return a routing error before creation. Check the error's correlation ID and whether the original caller receives it promptly. The latter test follows a proposed cross-service fix. Its expected result describes what to verify in each integration where the request can fail.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
