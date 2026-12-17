# The hundredth eligible reader changes how a channel delivers messages

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The hundredth eligible reader changes how a channel delivers messages](./assets-en/cover-16x9.jpg)

Imagine a community with a public lobby and a private incident channel. A hundred people are online, including 99 who can read incidents. When someone posts an update, the community's registration count and even its online count give the wrong input to the delivery decision. The service has to identify the online audience of this particular channel.

## Compute the audience before choosing the payload

An ordinary group has one conversation and a shared timeline. A community contains independently addressable text channels. Membership establishes the outer relationship. Channel admission and permission overrides determine who can receive content, inspect history and write. An unread badge or search hit can expose private activity just as surely as a misdirected message, so those features also need the channel boundary.

The December AstroIM design starts from the community's online roster and filters for users eligible to receive the channel message. With fewer than 100 eligible online targets it sends the full message. At 100 or more it sends a progress notification containing the latest conversation sequence. A person can remain eligible while using the application elsewhere. Explicit presence inside an open text room serves another purpose and should not silently become a subscription requirement.

![Channel audience filtering and the 100-recipient delivery threshold](./assets-en/diagram-1.png)

## Make the branch observable

Build a private test channel with 99 eligible online accounts. Send one message and inspect the delivery type. Bring an additional user online without admitting them to that channel and repeat. The eligible count is still 99. Give the additional account the required access and publish again. The same channel now has 100 eligible targets and should take the notification branch.

On that branch, let two messages arrive close together. The client can combine pending incremental reads for the same conversation and fetch through the advertised sequence. Merge records by conversation and sequence so that overlapping responses do not render the same message twice. A small notification reduces how much content is carried in the initial fan-out, while adding history reads and client recovery work.

Run the same fixtures against history, unread summaries and search. Users excluded from a private audience should see a consistent result at each entry point. The threshold documents a branch choice under the December integration contract. Establishing capacity for a million-member community requires a separate workload with specified hardware, online fraction, permission-evaluation cost, hot-channel traffic and history-read demand.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
