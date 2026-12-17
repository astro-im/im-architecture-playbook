# Every node is Up. Where did the group-send method go?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Every node is Up. Where did the group-send method go?](./assets/cover-16x9.jpg)

A direct message goes through, yet a group send fails with “no available instance.” The membership view is entirely green. Restarting the cluster would destroy the most revealing evidence in this incident: the caller can reach some business methods and has no eligible destination for one particular method.

## Inspect the method from the caller's side

Cluster membership tells you which processes joined. The business actor on a process still has to register the method it serves. The caller observes the available references and updates its route for that method. A historical group-send incident involved discovery failing to populate an empty routing ring. An operator looking only at the node count would have missed the empty ring throughout the incident.

![Checking a method route between membership and a successful RPC](./assets/diagram-1.png)

Record the module, method name, deployed version and number of references visible to the affected caller. Compare a working method from the same module. If the entire module is absent, check whether the deployment selected its service role and the process finished starting. If another method from that module is callable, inspect the missing method's registration and which version the caller expects. End the investigation with an actual call to the target method using a safe test fixture.

## Give an empty route a history

An empty set at startup can be transient while registration reaches the caller. An empty set after the final replica exits means there is no eligible destination left. Retaining an old reference to conceal that second condition sends requests to a retired instance. Record changes to the per-method reference count alongside member events so the two cases can be reconstructed later.

Build a small regression around two side-effect-free methods, A and B. In the first run, register only A in the test module. A should return normally, while B should produce a method-specific failure. Stop the entire module and compare the diagnostic with that earlier failure. In the second run, give A and B independent replicas. Stop the last replica serving B, wait for the discovery update and call A again. B's route should disappear while A continues to respond.

Those outcomes test registration, discovery and invocation. A group-send throughput claim would require traffic from realistic recipient populations and measurements beyond this route lookup.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
