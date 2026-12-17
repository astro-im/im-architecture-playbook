# Why Chat Discovery, Gateways, and Message Writes Need Different Metrics

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why Chat Discovery, Gateways, and Message Writes Need Different Metrics](./assets-en/cover-16x9.jpg)

At lunch, a wave of clients opens the chat app. Some wait at startup while colleagues who stayed online keep exchanging messages. Increasing write capacity sounds plausible if the only dashboard shows total requests per second. Before changing capacity, distinguish the three kinds of work those requests represent.

## Choosing an endpoint

Discovery maintains a view of the gateways a client can try. Its work for one client lasts from the lookup to the response. An updated view changes subsequent selections. Existing connections can keep carrying messages without consulting it again. During the lunchtime spike, compare the time spent waiting for lookup responses with the age of the endpoint view and the proportion of failed lookups. Stable heartbeats from established clients give you a useful comparison group.

## Keeping a socket open

A gateway owns resources that outlive any single request. It handles handshakes, tracks live sockets, monitors heartbeats, writes to connections, and cleans up sessions. If one gateway exits, the clients whose connections it owned may reconnect together. Capture the number of established connections alongside the rate of new handshakes. A flat total can hide a burst of replacements. Queue depth and time spent waiting to write show whether a connected client can actually receive work promptly.

![Discovery supplies candidate gateways, the gateway tracks connections, and the messaging service has a write queue.](./assets-en/diagram-1.png)

## Completing the chat operation

Once a gateway hands off a send, the messaging service applies the conversation's rules and handles the body and its sequence. A healthy socket can spend most of a send waiting for a business response. Compare time in the message queue with time spent writing a batch, and record the persistence outcome. For a slow history read, time the query separately. Adding gateway instances to an already healthy connection tier would leave that query untouched.

A staging exercise makes these boundaries visible. Hold some clients online while another group starts up. During a controlled gateway rollout, follow the devices attached to the retiring process and measure their reconnections separately. Finally, trace a write from an established connection through to its result. Mark which downstream wait, if any, travels back to the caller. Discovery, gateway, and messaging are distinct responsibilities in this design. Whether each can scale on its own depends on how the deployment allocates resources. Separate processes also introduce remote calls and startup dependencies that the rollout needs to exercise.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
