# Where should an RPC reply go after a new replica joins?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Where should an RPC reply go after a new replica joins?](./assets-en/cover-16x9.jpg)

Caller A sends a request to a service and waits. While the handler is working, a second replica joins the cluster. The next request might land on that new replica. The result already being computed still belongs to A. A routing table can identify a capable destination for a fresh call, but the table does not record who is waiting on the original one.

## Registration has a local and a cluster-wide scope

Across nodes, several service instances can intentionally offer the same method. Discovery gives the caller a set of eligible replicas to select from. Within one process, allowing two different implementations to claim the same public method makes dispatch depend on which class happened to register first. Validate local registrations during startup and report the method and conflicting implementations before the service opens for calls.

![Method discovery for new calls and the replyTo path for an existing call](./assets-en/diagram-1.png)

Once the caller has picked a replica, the request carries a reply destination, conventionally called `replyTo`. Preserve this reference across asynchronous handler work. Upon completion, send the result to that destination. Looking up the method again at completion would answer a different question about the current set of servers. If the waiting caller has gone away, the timeout and lifecycle rules of the original call determine its outcome. Another waiting caller does not inherit the reply.

## Freeze one request during a membership change

Start with a local test that declares the same public method on two different handler classes. Check that registration fails before serving traffic and identifies the conflict. A separate test should successfully register replicas from different instances. Keeping these cases separate prevents an overly strict check from breaking scale-out.

For the handoff test, pause a request inside its handler and record its identifier, caller and chosen replica. Add a second replica and confirm discovery has published the updated set. Release the paused handler and issue a new request with a different identifier. The first result should reach its original waiter once. The new request may select any eligible replica in the updated snapshot, including the original one. Count completions per waiter. Two total replies can hide one caller receiving both.

Registration and reply semantics have focused regression coverage. Rolling between deployed versions adds transport, discovery timing and caller lifetimes to that interaction. Repeating the paused-request test across actual nodes covers those additional conditions.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
