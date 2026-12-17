# What happens to an agent reply when the phone disconnects?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What happens to an agent reply when the phone disconnects?](./assets-en/cover-16x9.jpg)

A phone receives chunk 14 of an agent's reply and loses its connection. On the desktop, the same user can already see an approval button. Catching up on the missing text and deciding whether that button can still run are two different protocol problems. Giving the agent an ordinary chat account solves neither.

## Give a partial reply a lifetime

A reply can progress from queued to thinking, calling a tool and streaming, then finish, abort or fail. Writing each fragment to the primary database and scheduling an offline notification for it multiplies work by the number of fragments. If generation takes 15 seconds, waiting for completion means 15 seconds of blank screen before the first word. One design uses lightweight frames over a live connection and an in-memory or Redis ring buffer during generation.

Each frame carries a message ID, a chunk sequence and an offset. A reconnecting client reports its last contiguous chunk and can request the buffered remainder. Duplicate frames must leave the assembled text unchanged. At a terminal state, commit the assembled snapshot and metadata to durable history with a conversation sequence number. The chunk sequence describes progress within one reply. The conversation sequence places the committed reply among other messages. A bounded buffer also forces a recovery decision. What can an old client recover once the missing frames expire?

For example, a phone that reconnects after chunk 14 can ask for chunk 15 onward. A second delivery of chunk 14 must leave the existing text intact.

## Give agents explicit identities

A review agent and a documentation agent can trigger one another repeatedly in a shared channel. Include an actor type for humans, agents and system events. Increment a hop count on agent-triggered agent messages. In the example policy the gateway stops the chain at `hop_count >= 3`. A per-agent, per-group token bucket limits volume across independent chains. Select visible thread history and a rolling summary for the model. Reading the latest 50 messages from a busy group can mix three unrelated discussions and expose material outside the agent's scope.

![The gateway continues normal checks at hop counts one and two, and stops at three.](./assets-en/diagram-1.png)

## Give a button one authoritative outcome

Keep the original card payload and apply versioned changes to its state. A confirmation carries the state version displayed when the user clicked. The server compares that version before accepting the transition, then broadcasts the new state to the user's online devices. Delay the mobile patch and submit the old button action again. Check how many times the underlying work ran. Two grey buttons alone prove little about execution.

Finally, map where message snapshots, tool results and model inputs travel. Connecting an internal repository or approval system to chat adds data to that route. The deployment decision includes where records persist, which links require encryption and which model calls must stay inside the organization's network. These are protocol and deployment choices to test against a team's requirements, without treating an illustrative delay or message count as a production measurement.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
