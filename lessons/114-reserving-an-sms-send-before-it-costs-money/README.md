# Reserving an SMS send before it costs money

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Reserving an SMS send before it costs money](./assets/cover-16x9.jpg)

A user taps “send code,” sees a spinner, and taps again on another device. Both screens may show a perfectly reasonable 60-second countdown. The SMS provider still receives whatever the backend submits. The important decision happens before that paid call, at the point where the service reserves permission to send.

## Make the reservation indivisible

Start with a one-use verification result that the server validates for the requested purpose. A registration challenge belongs to registration. Then check sliding windows for the destination phone number, source IP, network prefix and device together. In the design here, a Redis Lua operation checks all four limits first and records the reservation only if all four allow it. A denial on the final check should leave the other counters available for eligible requests.

As an illustration, the source policy gives a destination one send per minute and five in 24 hours. The short window covers impatient retries. The daily window limits how often a recipient has to receive a message. For the IP window, remember that many people on campus can share an address. Select and evaluate that threshold with shared-network registrations in the sample.

![Verification, rate limits and SMS spending controls](./assets/diagram-1.png)

## Keep a budget at the provider boundary

A reservation answers whether this particular request is eligible. A separate budget at the outbound sender accounts for the service as a whole. Give domestic and international routes distinct budgets, enable the destinations the product serves, and define what happens when a route reaches its ceiling. One example pauses invitations while preserving a separately budgeted account-recovery route. Alert the operator at the point that policy actually takes effect.

A risk score can introduce an extra verification step for an uncertain registration. A temporary restriction on invitations by a new account gives reviewers a narrower action than denying account recovery. Assess the cost to legitimate users by tracking completed registrations alongside paid sends.

## Exercise the handoff

Use a provider stub and two nearly simultaneous requests from test devices for the same destination. Check the number of reservations and actual provider submissions. In a separate case, exhaust a single test window and confirm the other counters stay unchanged on rejection. Finally, lower the test route's budget, send ordinary invitation and recovery requests, and inspect which ones reach the stub. This last check establishes whether the promised recovery route still exists when the spending limit matters.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
