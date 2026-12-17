# When an actor span disappears from a message trace

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When an actor span disappears from a message trace](./assets-en/cover-16x9.jpg)

A broker recorded an incoming RPC and its outgoing response. Between those entries, the trace showed a blank where the actor's processing span should have been. Asking which actor lost the message would have sent the investigation in the wrong direction. In this case, the observer itself had missed the call.

![Ingress, context propagation and queue timing across actor boundaries](./assets-en/diagram-1.png)

## What the missing span revealed

In a historical AstroIM integration, the broker interceptors captured ingress and egress. The relevant RPC method was private, which prevented the Guice interceptor used there from observing it. After the method's visibility changed to protected, the team could check for the actor-processing span under the same trace ID. That fix applies to the interception mechanism in that integration. A service or repository method outside its coverage still needs its own observation point.

Use a known successful request as a control. Collect its application result independently, then look for ingress, actor execution and egress under the sampling configuration being investigated. If a successful control has the same hole, inspect the instrumentation and export pipeline before treating the hole as evidence of a failed operation.

## Carry identity across the handoff

An actor may enqueue another actor's work on a different thread. Attach the trace context and an anonymous business request ID to the work that crosses the boundary. Give a derived event a reference to its parent. The original caller’s thread-local state alone cannot identify a task after it moves through a mailbox.

Queue entry and execution start answer different questions. Recording both allows an operator to distinguish waiting for a worker from time spent inside the method. The number of actor hops can vary with the request. Trace the handoffs the running path actually takes.

## Observe persistence on its own clock

A response can leave the broker after a write task has been submitted and before the database commits it. In a test, delay the writer, record the response, then let the write complete and independently read the message. Compare submission, completion and the time the collector made the trace searchable.

Keep the result of the read beside the trace. If the message exists but the completion event is missing, check its instrumentation, sampling and export delays. If the write really failed, retain that outcome as a separate event tied to the original request. The two cases need different repairs.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
