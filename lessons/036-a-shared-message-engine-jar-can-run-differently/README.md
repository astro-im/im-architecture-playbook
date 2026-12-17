# A shared message-engine JAR can run differently in two services

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A shared message-engine JAR can run differently in two services](./assets/cover-16x9.jpg)

Both the direct-chat service and the group service compile against the same extracted engine. Only the direct-chat application's injection configuration scans the engine package. The group service still runs its own send method. That combination is entirely workable, but an apparently successful build tells the person doing the migration remarkably little about which code handled a real message.

## Ask three different questions of the build

Start with Maven. Both business modules depend on `im-message-core` and the cluster foundation. The engine itself depends on the foundation for common coordination facilities. A reverse dependency from the foundation back into the engine would create a cycle. Keep routing interfaces at the foundation boundary and let domain code decide how a recipient or a group maps onto those interfaces.

Next look at Guice configuration. Moving a class changes its package name. A class can be present on the runtime classpath while a scanner following an old package prefix never discovers its binding. The direct-message configuration includes the extracted engine's package, while the group configuration keeps its own scan roots. A group caller can directly use a shared error type or a text-filtering utility without starting the default write pipeline.

Finally, identify the call sites. In the group service, the send method still saves the body locally and submits an asynchronous database operation. Shared code for sequence numbers, history reads or PostgreSQL batching remains meaningful only with the right application and conversation context. Conditions such as who may speak in a group belong with the domain that enforces them.

![Dependency direction, shared components and observable message behavior after extraction](./assets/diagram-1.png)

## Verify the migration from outside the package

Boot both applications with their normal injection configuration. Send a direct message and follow its ID through the default pipeline into history. In the group application, send one permitted text and one that the test group's policy rejects. Check the accepted message's local save and task submission. Verify that the rejected message never enters storage. Those observations test wiring and domain behavior together.

One more package reference deserves its own test. Change the logging level for the relocated writer class in the test configuration and send another message. An asynchronous logger configured under the old name can quietly leave a working writer invisible during an incident. This extraction changes the set of services that must rebuild when the engine changes. Any claim about improved capacity would need measurements from the running services.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
