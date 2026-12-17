# Testing both directions of a rolling actor-cluster upgrade

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Testing both directions of a rolling actor-cluster upgrade](./assets-en/cover-16x9.jpg)

The deployment platform says the old gateway has stopped. A surviving node still shows its peer as Leaving. Meanwhile the first new replica has joined successfully, but no old-version caller has sent it a business request. These are two open questions for the rollout. Has the old member left from the cluster's perspective, and can the versions that now coexist exchange useful messages?

## Watch the departure from a surviving node

Stop admission at the old ingress first, so it takes on less new work. Initiate coordinated departure and observe the member transitions from another node. The two-node regression checks that the observer sees Exiting or removal. Looking up the old process on its former host cannot reveal how long a peer continued to route work toward it.

![Coordinated departure and a bidirectional mixed-version envelope test](./assets-en/diagram-1.png)

Record when admission stops, when the old method references disappear from the caller's view and when outstanding requests return or reach their defined failure outcome. Keep a test request running on a surviving path. This gives the release operator both a membership observation and evidence that the remaining service can still complete work.

## Exercise the wire contract with two builds

A same-version CBOR round trip tests whether one build can encode and decode its internal request envelope. A rolling upgrade creates two additional combinations. Send an envelope written by the old build to a new reader, and send an envelope written by the new build to an old reader. For each pair, record the method, test correlation identifier, expected reply destination and actual completion. Successful decoding alone can conceal a lost context field that leaves a caller waiting indefinitely.

Keep the first new cohort small while these checks run. If either direction fails, pause expansion and exercise the planned rollback. Repeat the same request and response cases after rollback, including message types that could have been produced while the builds coexisted. If the release also changes persisted data, check whether the restored build can read what was written during that interval.

Two-node departure and same-version serialization have focused regression coverage. Record mixed-version results against the exact build pair proposed for deployment. That record lets a later operator distinguish a tested rollback path from an assumption about wire compatibility or the duration of a production rolling window.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
