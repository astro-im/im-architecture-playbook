# Refreshing one access token while ten requests wait

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Refreshing one access token while ten requests wait](./assets/cover-16x9.jpg)

A chat tab wakes up and issues ten requests just as its access token expires. The server can renew the token successfully and the whole page can still hang. One way to reach that state is to put the refresh command behind ordinary requests that are themselves waiting for refresh. Another is to route the successful reply somewhere other than the waiting client call.

## Identify the work that should join

Classify the original failure before asking for a refresh. An explicit expiry signal can justify renewal for this session. An ordinary permission rejection has a different outcome. The JS SDK's user service shares an in-flight refresh promise so concurrently affected callers can await a single operation. Once that operation ends, another genuine expiry can start new work. Tie ownership to the session generation so a reply arriving after an account switch stays with its original owner.

![A shared token refresh and the route back to waiting requests](./assets/diagram-1.png)

## Give the control command a route in both directions

Queue ordinary operations that need a valid token and give the renewal command an independent chance to run. On the server, initial authentication may need a reply addressed to a connection that has yet to acquire user context. A refresh on an established session has that context already. The documented path returns its result over the user's online connection as an ordinary RPC response. The SDK matches the business correlation field `c_id` to its pending refresh call.

These are distinct milestones in a trace. First, a refresh leaves the client. Next, the server accepts it. Then the matching response settles the client promise. Only now can the scheduler consider admitting waiting operations. A success counter on the credential service cannot show that the response found the right connection.

## Resume each request under its own rules

In a controlled run, give one of the ten requests a deadline that expires while the others wait. On successful renewal, release eligible work, settle the expired request and apply each method's replay policy before sending anything a second time. Count actual refreshes, waiting callers and actual business writes separately.

For a second run, sign out while renewal is in progress and sign in with another test account. Deliver the old response late. Inspect both queues and session generations. Nothing about the original renewal should release work for the new account. Stage, elapsed time and opaque test correlation IDs are sufficient to diagnose the entire sequence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
