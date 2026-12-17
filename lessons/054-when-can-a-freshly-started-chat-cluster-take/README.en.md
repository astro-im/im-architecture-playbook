# When can a freshly started chat cluster take traffic?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When can a freshly started chat cluster take traffic?](./assets-en/cover-16x9.jpg)

A new installation has a running process for every selected service. The navigation endpoint answers its probe. A returning user still cannot send a message. To find where startup actually stopped, follow that user's request from the first directory lookup through receipt at a second account.

## Read the startup order in the deployed configuration

The startup script launches the configured seed services first. It starts the other selected business services afterward and schedules navigation later. A seed gives processes an initial contact for joining the cluster. Each business process still has its own dependencies to initialize and methods to register. On a reduced installation, begin with the list of services that the operator actually selected. Waiting for a role that was never selected produces a convincing but misleading startup timeout.

![Seed startup, business registration, gateway readiness and a two-account smoke test](./assets-en/diagram-1.png)

Navigation exposes separate liveness and readiness checks. Its readiness result establishes whether that local Pekko member is Up. For an ingress process with several required listeners, inspect the result for all its bindings. A partial bind failure can cause startup to roll back. Observing one briefly open port can tell a very different story from the final process state.

## Use two accounts and keep the message ID

First, run a deliberately incomplete deployment in isolation. Bring up navigation and ingress while leaving a send dependency unavailable. Record when the processes start, when members appear, when the required method registers, what the entry point advertises and where the business operation fails. A responding directory and a missing send route are compatible observations. The failed step should identify the dependency that will prevent a user from completing the operation.

Now start the full selection of services. From two independent test accounts, read the directory, connect, authenticate, send a distinctively labeled message and verify that the other account sees the same identifier. Exercise offline recovery by syncing the conversation again from a known earlier cursor. Check the recovered message against the original. Record elapsed time and the first failed checkpoint for each run so the next release has something comparable.

The script order and the local navigation probe are existing implementation details. The two-account exchange is a release acceptance procedure. Run it explicitly when deciding to admit traffic, since those earlier signals alone cover only parts of the path a user needs.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
