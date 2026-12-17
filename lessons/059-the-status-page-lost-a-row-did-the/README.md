# The status page lost a row. Did the cluster lose a node?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The status page lost a row. Did the cluster lose a node?](./assets/cover-16x9.jpg)

A group send slows down just as one node disappears from a dashboard. The timing makes node failure an attractive explanation. Yet the status page could simply be drawing its rows from the current batch of metric samples. One slow collector would then erase a healthy node from the display, exactly when you need to see what that node is doing.

## Build the row from membership

Read node identity and membership state from the cluster view. Record changes in reachability and the method instances visible to callers. A node can become unreachable before it is removed, and a single missed metrics response settles neither question. Keep the member's row visible while it remains in that view. Attach the time of the last valid sample and mark a missing current value as stale or unknown. Filling in zero changes a statement about missing information into a false measurement.

![Membership events, request stages and sample freshness on separate timelines](./assets/diagram-1.png)

For business impact, follow a few representative requests. Capture when each enters the queue, starts executing and returns to the caller. Keep the service role with the measurement. Ingress, message processing, conversation state and push delivery can have different capacity constraints. When the membership is stable and the wait before one role grows across several samples, inspect that queue and the service it depends on. A single cluster-wide latency average hides which stage absorbed the extra time.

## Produce two incidents that look alike on a red dot

Pause only the metrics collection for one test node while two accounts continue to exchange identified messages. The member should remain visible and calls should complete. The metric cell should show its age or absence. If the entire row vanishes, the dashboard is deriving identity from sample delivery.

Restore collection. This time slow down a test handler while keeping membership and health checks active. Submit enough representative work for requests to wait behind it. Check queue waiting time and execution time separately, alongside the user-observed response latency. You should now see evidence on the business path while samples continue to arrive.

Choose alert thresholds using the deployment's sampling interval and its observed request behavior. The two exercises verify whether operators can distinguish missing observations from slower work. Neither exercise alone sets a universal threshold for declaring a node lost.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
