# What happens to the next task when a pooled actor fails?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What happens to the next task when a pooled actor fails?](./assets-en/cover-16x9.jpg)

Send requests tagged with a hundred different conversation keys into a service with a much smaller worker pool. If you plot the number of workers against the number of distinct keys, the two curves should diverge. A bound on workers makes resource consumption easier to reason about. It also creates a way for two unrelated conversations to slow each other down.

## Two choices determine where a task runs

The cluster first selects an instance registered for the requested business method. Within that instance, the service uses the business key to select a slot in a bounded worker pool. Several keys can share a worker. Knowing the conversation ID alone tells you little about its neighbors unless you also know which instance and slot handled the request.

![Service instance selection followed by a bounded local worker pool](./assets-en/diagram-1.png)

To check the bound, submit many more distinct keys than there are slots and observe live workers throughout the run. A count taken only after the traffic finishes can miss transient excess. To check contention, give one slot a slow task and compare subsequent requests there with requests routed elsewhere. Record enqueue, start and finish times for each test operation. Long queue waits alongside normal processing times point toward a busy neighbor. A process-wide average can make this almost invisible.

## Make one task fail, then end a worker

Put two labeled tasks into the same slot. Make A throw a controlled application error and arrange for B to succeed. If the handler contains the error at the task boundary, A's caller should receive a failure and B should still run. Check the identity and count of both completions. A successful second call tells you nothing about whether the first caller ever received a result.

In a separate run, terminate the test worker itself. Observe that the lifecycle mechanism can create a replacement and that later work completes. The creation of the replacement supplies no outcome for the interrupted operation. Preserve an explicit failure or unknown result according to the caller's contract.

The lifecycle regression supports the worker-count bound under high key cardinality. “A million conversations” describes the design problem. A sustainable request rate or latency target for that population depends on the distribution of work across slots and on measurements in the intended deployment.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
