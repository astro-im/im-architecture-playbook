# What does it cost to own an IM service for three years?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What does it cost to own an IM service for three years?](./assets-en/cover-16x9.jpg)

An architecture review for an enterprise messaging app has three bids on the table. One proposes building the engine, one offers a managed service, and one licenses an engine to run in the customer's data center. Before comparing prices, agree on what happens when a laptop comes back online after a day away. Someone has to own message recovery, history retention and the behavior of every supported client.

The worked example assumes 500,000 registered accounts, 200,000 monthly active users at maturity, 50,000 daily users and roughly 15,000 simultaneous connections at peak. It covers iOS, Android, web and desktop, with at least a year of message history. The following figures are illustrative budgets in Chinese yuan (RMB). Hosting restrictions can eliminate a bid before price enters the discussion.

![Building, buying a managed service and operating a licensed messaging system](./assets-en/diagram-1.png)

## Put engineering time on the build estimate

Start with two backend engineers, three client engineers and one person covering test and operations. At an assumed fully loaded RMB 400,000 per person per year, six people in year one and four in each subsequent year cost RMB 5.6 million in labor alone. The example's broader three-year build estimate runs from RMB 6 million to RMB 12 million or more. Test infrastructure and the time spent maintaining clients belong in the review.

Take a lost acknowledgment. The sender may retry a message that the server already stored. The engine needs a stable identity for deduplication, a sequence for recovery and compatible behavior on all four client families. A working WebSocket demo covers only the beginning of that job.

## Read the unit on the vendor quote

The managed-service example grows through approximately 50,000, 150,000 and 200,000 or more monthly users over three years. Its detailed estimate totals RMB 1.75–3.5 million or more. Ask what happens to the bill when history retention increases, groups grow or every message triggers a moderation callback. Also trace how historical data would be exported for a move.

For the self-hosted option, the example budgets RMB 150,000–400,000 for licensing and initial delivery and RMB 150,000–250,000 for infrastructure. Its overall range of RMB 300,000–800,000 assumes marginal part-time integration and operations work. The proposed four to eight 8-vCPU, 16-GB nodes are a sizing hypothesis. Message volume, attachment storage and recovery headroom all need measurements.

Before selecting a route, price the same workload and staff responsibilities in each bid. Then exercise a mobile reconnect and verify receipt, deduplication and ordered history on another client. That small test gives the committee a concrete capability to assign to an owner and a budget.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
