# A Pekko member joined the second site. Why are clients still using the first?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A Pekko member joined the second site. Why are clients still using the first?](./assets/cover-16x9.jpg)

The second site's gateway appears in the cluster member list. A client refreshes its connection settings and gets the first site's endpoint again. Both observations can be correct. The cluster knows about a process, the service registry knows which actors accept a method, and the client directory knows which public entry points it can advertise. Those three records can change at different times.

## Who needs to reach this address?

Start with the listener, the address the process binds locally. Peers use the advertised cluster address to establish inter-node communication. A client follows an endpoint published by the navigation service. A container might bind on all its interfaces, advertise a private hostname across a routed link and serve external clients through a public entry point. Copying one string into all three settings can give the operator a working local connection and leave remote peers unable to reach their destination.

![Membership, method discovery and endpoint directory refresh](./assets/diagram-1.png)

Check the advertised address from each peer's network vantage point. A successful local check only exercises the path available to that host. For a business request, inspect the actor references returned for its method by Pekko Receptionist. A member address supplies no evidence about which business method the process has registered.

## Observe the three clocks

When a subscriber starts, the initial membership snapshot includes nodes that were already Up before subscription. Later events describe changes. For navigation, a membership change prompts a directory refresh. Startup also reads a directory snapshot, and periodic reconciliation handles changes that have no matching membership event.

Use two test nodes and record when the new member first becomes visible, when a harmless method on the intended instance first replies, and when the navigation snapshot first publishes the new entry point. Preserve all three timestamps. The gap between them identifies which owner to investigate when an application keeps returning to the old site.

Then change only a test endpoint in the directory configuration. Hold membership constant and read the snapshot after reconciliation. The new value should appear even though there was no join or leave to prompt a refresh. These checks exercise membership subscription and directory convergence. Inter-site latency, recovery after a site outage and the safety of a cross-site rollout each require a separate exercise.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
