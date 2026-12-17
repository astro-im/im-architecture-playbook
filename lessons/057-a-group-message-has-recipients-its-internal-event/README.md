# A group message has recipients. Its internal event has subscribers.

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A group message has recipients. Its internal event has subscribers.](./assets/cover-16x9.jpg)

A room spans three nodes. Sending one group message may involve several cross-node requests and a separate notification to an internal service. When a user reports seeing two copies, “the event fired once” is an incomplete answer. You need to know which recipients appeared in each delivery batch and what the internal subscriber did with its own copy.

## Group recipients by the instance selected for them

Start with the audience for the business operation. Resolve the delivery method for each target, then collect targets that share the same selected instance. Send that instance a batch containing its portion of the audience. Suppose Ada and Ben resolve to instance A, and Cam and Dev to B. Two batches can carry four recipients. Counting inter-node sends measures the groups produced by routing. It leaves the connection lookup and delivery outcome for each person unobserved.

![Recipient batching and internal event-copy handling on separate paths](./assets/diagram-1.png)

This arrangement reduces repeated work between nodes when recipients share an instance. It still requires downstream delivery checks. Acknowledging receipt of a batch could otherwise make the four-person example look successful even if only three people got the message.

## Follow the copy independently

An internal subscriber listens for the action that produced the event. It receives a copy to do its own work while the original request completes on its existing path. The copy carries a marker so processing it does not cause another distribution to the same subscription set. Keep an original correlation identifier for diagnosis, then record the recipient or subscriber as the destination of each individual outcome.

To exercise the distinction, create two test instances with several synthetic recipients on each and one internal observer. Verify the selected instance and members of each batch. Count visible deliveries per recipient and consumptions at the observer separately. Then add another observer and make one fail in a controlled way. Its failure should be visible on that subscription while the original operation and healthy observer retain their own outcomes.

That test establishes which targets the router grouped and how internal copies behaved. It cannot predict throughput in a very large room or how much compensation work will accumulate when an instance goes offline. Those measurements require realistic audience placement and a separate recovery exercise.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
