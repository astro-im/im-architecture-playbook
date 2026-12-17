# IM Architecture Playbook by AstroIM

> **English** | [简体中文](./README.zh-CN.md)

A complete, bilingual (**English + 简体中文**) production-grade Instant Messaging (IM) engineering curriculum — **16 series, 168 deep-dive lessons** with architecture diagrams covering reliable delivery, system architecture, transport protocols, write engines, storage, cluster routing, capacity & recovery, multi-device sync, cross-platform SDKs, E2EE, offline push, governance, communities, real-time audio/video, AI chat assistants, and self-hosted delivery.

> **Official Website & Live Docs**: [https://astro-talk.org/](https://astro-talk.org/) · **中文官网**: [https://cn.astro-talk.org/](https://cn.astro-talk.org/) · **Web Demo**: [https://web.astro-talk.org/](https://web.astro-talk.org/)  
> **DEV.to**: [dev.to/astroim](https://dev.to/astroim) · **Hashnode**: [astroim.hashnode.dev](https://astroim.hashnode.dev) · **YouTube**: [@AstroIM_dev](https://www.youtube.com/@AstroIM_dev) · **X**: [@Loecmc](https://x.com/Loecmc)

---

## Curriculum Overview

| Series | Topic | Lessons |
| :---: | :--- | :---: |
| 01 | [Series 01 · Reliable Messaging Engineering](#series-01--reliable-messaging-engineering) | 5 |
| 02 | [Series 02 · IM System Architecture Overview](#series-02--im-system-architecture-overview) | 6 |
| 03 | [Series 03 · Access Layer & Transport Protocols](#series-03--access-layer--transport-protocols) | 20 |
| 04 | [Series 04 · Message Write Engine & Delivery](#series-04--message-write-engine--delivery) | 9 |
| 05 | [Series 05 · Data & Storage Architecture](#series-05--data--storage-architecture) | 9 |
| 06 | [Series 06 · Cluster Routing & Service Governance](#series-06--cluster-routing--service-governance) | 11 |
| 07 | [Series 07 · Production Architecture: Capacity, Fault Isolation & Recovery](#series-07--production-architecture-capacity-fault-isolation--recovery) | 15 |
| 08 | [Series 08 · Conversations & Multi-Device Sync](#series-08--conversations--multi-device-sync) | 10 |
| 09 | [Series 09 · Cross-Platform SDK Architecture & Integration](#series-09--cross-platform-sdk-architecture--integration) | 13 |
| 10 | [Series 10 · End-to-End Encryption (E2EE) & Key Lifecycle](#series-10--end-to-end-encryption-e2ee--key-lifecycle) | 7 |
| 11 | [Series 11 · Notification Center & Offline Push](#series-11--notification-center--offline-push) | 7 |
| 12 | [Series 12 · Identity, Privacy & Content Governance](#series-12--identity-privacy--content-governance) | 13 |
| 13 | [Series 13 · Groups, Communities & Channels](#series-13--groups-communities--channels) | 13 |
| 14 | [Series 14 · Rich Media & Real-Time Audio/Video](#series-14--rich-media--real-time-audiovideo) | 10 |
| 15 | [Series 15 · AI Chat Assistant Architecture](#series-15--ai-chat-assistant-architecture) | 10 |
| 16 | [Series 16 · Self-Hosting, Multi-Tenancy & Commercial Delivery](#series-16--self-hosting-multi-tenancy--commercial-delivery) | 10 |

---

## All Lessons

### Series 01 · Reliable Messaging Engineering

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 001 | [Why Your IM App Still Loses Messages Over TCP (And How to Build a 3-Stage ACK Loop)](./lessons/01-why-your-im-app-still-loses-messages-over/README.md) | [中文](./lessons/01-why-your-im-app-still-loses-messages-over/README.zh-CN.md) | 2 | [Read](https://dev.to/astroim/why-your-im-app-still-loses-messages-over-tcp-and-how-to-build-a-3-stage-ack-loop-b6l) |
| 002 | [Why Retries Create Duplicate Chat Messages (And How to Build End-to-End IM Idempotency)](./lessons/02-why-retries-create-duplicate-chat-messages-and-how/README.md) | [中文](./lessons/02-why-retries-create-duplicate-chat-messages-and-how/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/why-retries-create-duplicate-chat-messages-and-how-to-build-end-to-end-im-idempotency-21l4) |
| 003 | [Why Group Chat Messages Arrive Out of Order: Per-Conversation Monotonic `seq` and the Multi-Device Clock Trap](./lessons/03-why-group-chat-messages-arrive-out-of-order/README.md) | [中文](./lessons/03-why-group-chat-messages-arrive-out-of-order/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/why-group-chat-messages-arrive-out-of-order-per-conversation-monotonic-seq-and-the-multi-device-30m2) |
| 004 | [A chat client received message 103. Where are 101 and 102?](./lessons/04-a-chat-client-received-message-103-where-are/README.md) | [中文](./lessons/04-a-chat-client-received-message-103-where-are/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-04-a-chat-client-received-message-103-where-are-101-and-102-2424) |
| 005 | [One read position for a phone and a desktop](./lessons/05-one-read-position-for-a-phone-and-a/README.md) | [中文](./lessons/05-one-read-position-for-a-phone-and-a/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-05-one-read-position-for-a-phone-and-a-desktop-45d8) |

### Series 02 · IM System Architecture Overview

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 006 | [Why One Chat Message Reaches Bob's Desktop Before His Phone](./lessons/006-why-one-chat-message-reaches-bob-s-desktop/README.md) | [中文](./lessons/006-why-one-chat-message-reaches-bob-s-desktop/README.zh-CN.md) | 1 | — |
| 007 | [Why Chat Discovery, Gateways, and Message Writes Need Different Metrics](./lessons/007-why-chat-discovery-gateways-and-message-writes-need/README.md) | [中文](./lessons/007-why-chat-discovery-gateways-and-message-writes-need/README.zh-CN.md) | 1 | — |
| 008 | [Why a Recalled Message Can Linger in the Inbox Preview](./lessons/008-why-a-recalled-message-can-linger-in-the/README.md) | [中文](./lessons/008-why-a-recalled-message-can-linger-in-the/README.zh-CN.md) | 1 | — |
| 009 | [Where a Thousand-Member Group Send Begins to Differ from a Direct Message](./lessons/009-where-a-thousand-member-group-send-begins-to/README.md) | [中文](./lessons/009-where-a-thousand-member-group-send-begins-to/README.zh-CN.md) | 1 | — |
| 010 | [Which Event Turns a Group Message into “Sent”?](./lessons/010-which-event-turns-a-group-message-into-sent/README.md) | [中文](./lessons/010-which-event-turns-a-group-message-into-sent/README.zh-CN.md) | 1 | — |
| 011 | [Should the Shared Message Engine Run Inside Each Chat Service?](./lessons/011-should-the-shared-message-engine-run-inside-each/README.md) | [中文](./lessons/011-should-the-shared-message-engine-run-inside-each/README.zh-CN.md) | 1 | — |

### Series 03 · Access Layer & Transport Protocols

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 012 | [QR sign-in has two clients and one decision](./lessons/11-qr-sign-in-has-two-clients-and-one/README.md) | [中文](./lessons/11-qr-sign-in-has-two-clients-and-one/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-11-qr-sign-in-has-two-clients-and-one-decision-46bj) |
| 013 | [A heartbeat that can tell when a mobile chat session has gone quiet](./lessons/12-a-heartbeat-that-can-tell-when-a-mobile/README.md) | [中文](./lessons/12-a-heartbeat-that-can-tell-when-a-mobile/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-12-a-heartbeat-that-can-tell-when-a-mobile-chat-session-has-gone-quiet-3358) |
| 014 | [Which address should a chat gateway use behind a proxy?](./lessons/13-which-address-should-a-chat-gateway-use-behind/README.md) | [中文](./lessons/13-which-address-should-a-chat-gateway-use-behind/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-13-which-address-should-a-chat-gateway-use-behind-a-proxy-2bg0) |
| 015 | [Reconnecting on a train takes more than a new socket](./lessons/14-reconnecting-on-a-train-takes-more-than-a/README.md) | [中文](./lessons/14-reconnecting-on-a-train-takes-more-than-a/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-14-reconnecting-on-a-train-takes-more-than-a-new-socket-4fge) |
| 016 | [A fast DNS answer can still lose the endpoint race](./lessons/016-a-fast-dns-answer-can-still-lose-the/README.md) | [中文](./lessons/016-a-fast-dns-answer-can-still-lose-the/README.zh-CN.md) | 1 | — |
| 017 | [Where WebSocket and native TCP meet in a messaging gateway](./lessons/017-where-websocket-and-native-tcp-meet-in-a/README.md) | [中文](./lessons/017-where-websocket-and-native-tcp-meet-in-a/README.zh-CN.md) | 1 | — |
| 018 | [What a socket close can tell you about a disconnect](./lessons/018-what-a-socket-close-can-tell-you-about/README.md) | [中文](./lessons/018-what-a-socket-close-can-tell-you-about/README.zh-CN.md) | 1 | — |
| 019 | [The Protobuf message parsed. Why is the old chat screen blank?](./lessons/019-the-protobuf-message-parsed-why-is-the-old/README.md) | [中文](./lessons/019-the-protobuf-message-parsed-why-is-the-old/README.zh-CN.md) | 1 | — |
| 020 | [A SCRAM login still has work to do after the server says yes](./lessons/020-a-scram-login-still-has-work-to-do/README.md) | [中文](./lessons/020-a-scram-login-still-has-work-to-do/README.zh-CN.md) | 1 | — |
| 021 | [Airplane mode should stop the connector's clock](./lessons/021-airplane-mode-should-stop-the-connector-s-clock/README.md) | [中文](./lessons/021-airplane-mode-should-stop-the-connector-s-clock/README.zh-CN.md) | 1 | — |
| 022 | [Three callers, one connection probe, three deadlines](./lessons/022-three-callers-one-connection-probe-three-deadlines/README.md) | [中文](./lessons/022-three-callers-one-connection-probe-three-deadlines/README.zh-CN.md) | 1 | — |
| 023 | [Refreshing one access token while ten requests wait](./lessons/023-refreshing-one-access-token-while-ten-requests-wait/README.md) | [中文](./lessons/023-refreshing-one-access-token-while-ten-requests-wait/README.zh-CN.md) | 1 | — |
| 024 | [Send “on my way” twice and compare the right bytes](./lessons/024-send-on-my-way-twice-and-compare-the/README.md) | [中文](./lessons/024-send-on-my-way-twice-and-compare-the/README.zh-CN.md) | 1 | — |
| 025 | [A TCP read can end halfway through the length field](./lessons/025-a-tcp-read-can-end-halfway-through-the/README.md) | [中文](./lessons/025-a-tcp-read-can-end-halfway-through-the/README.zh-CN.md) | 1 | — |
| 026 | [Three requests share an MQTT topic. Which caller owns the next reply?](./lessons/026-three-requests-share-an-mqtt-topic-which-caller/README.md) | [中文](./lessons/026-three-requests-share-an-mqtt-topic-which-caller/README.zh-CN.md) | 1 | — |
| 027 | [A PUBACK arrived. Why did the chat send still fail?](./lessons/027-a-puback-arrived-why-did-the-chat-send/README.md) | [中文](./lessons/027-a-puback-arrived-why-did-the-chat-send/README.zh-CN.md) | 1 | — |
| 028 | [When does the five-second request timeout start?](./lessons/028-when-does-the-five-second-request-timeout-start/README.md) | [中文](./lessons/028-when-does-the-five-second-request-timeout-start/README.zh-CN.md) | 1 | — |
| 029 | [After reconnect, who owns the second attempt?](./lessons/029-after-reconnect-who-owns-the-second-attempt/README.md) | [中文](./lessons/029-after-reconnect-who-owns-the-second-attempt/README.zh-CN.md) | 1 | — |
| 030 | [Three kinds of update can arrive on the same chat connection](./lessons/030-three-kinds-of-update-can-arrive-on-the/README.md) | [中文](./lessons/030-three-kinds-of-update-can-arrive-on-the/README.zh-CN.md) | 1 | — |
| 031 | [One MQTT fixture across Java, JavaScript and C++](./lessons/031-one-mqtt-fixture-across-java-javascript-and-c/README.md) | [中文](./lessons/031-one-mqtt-fixture-across-java-javascript-and-c/README.zh-CN.md) | 1 | — |

### Series 04 · Message Write Engine & Delivery

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 032 | [When a group chat outgrows the per-user inbox](./lessons/15-when-a-group-chat-outgrows-the-per-user/README.md) | [中文](./lessons/15-when-a-group-chat-outgrows-the-per-user/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-15-when-a-group-chat-outgrows-the-per-user-inbox-cj5) |
| 033 | [A client that has seen message 120 may only acknowledge 114](./lessons/033-a-client-that-has-seen-message-120-may/README.md) | [中文](./lessons/033-a-client-that-has-seen-message-120-may/README.zh-CN.md) | 1 | — |
| 034 | [What can a message write pipeline actually report?](./lessons/034-what-can-a-message-write-pipeline-actually-report/README.md) | [中文](./lessons/034-what-can-a-message-write-pipeline-actually-report/README.zh-CN.md) | 1 | — |
| 035 | [One direct-message forward can reach a user with two devices](./lessons/035-one-direct-message-forward-can-reach-a-user/README.md) | [中文](./lessons/035-one-direct-message-forward-can-reach-a-user/README.zh-CN.md) | 1 | — |
| 036 | [A shared message-engine JAR can run differently in two services](./lessons/036-a-shared-message-engine-jar-can-run-differently/README.md) | [中文](./lessons/036-a-shared-message-engine-jar-can-run-differently/README.zh-CN.md) | 1 | — |
| 037 | [Four IDs to follow when a chat send is retried](./lessons/037-four-ids-to-follow-when-a-chat-send/README.md) | [中文](./lessons/037-four-ids-to-follow-when-a-chat-send/README.zh-CN.md) | 1 | — |
| 038 | [Three sends reveal where direct and group chat need different policies](./lessons/038-three-sends-reveal-where-direct-and-group-chat/README.md) | [中文](./lessons/038-three-sends-reveal-where-direct-and-group-chat/README.zh-CN.md) | 1 | — |
| 039 | [Pause the database worker to find out what a group send receipt means](./lessons/039-pause-the-database-worker-to-find-out-what/README.md) | [中文](./lessons/039-pause-the-database-worker-to-find-out-what/README.zh-CN.md) | 1 | — |
| 040 | [Which messages can an application write-ahead log recover?](./lessons/040-which-messages-can-an-application-write-ahead-log/README.md) | [中文](./lessons/040-which-messages-can-an-application-write-ahead-log/README.zh-CN.md) | 1 | — |

### Series 05 · Data & Storage Architecture

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 041 | [Five Years of Chat History Behind One Scrollback Cursor](./lessons/041-five-years-of-chat-history-behind-one-scrollback/README.md) | [中文](./lessons/041-five-years-of-chat-history-behind-one-scrollback/README.zh-CN.md) | 1 | — |
| 042 | [A Message WAL Has Two Positions Worth Recording](./lessons/042-a-message-wal-has-two-positions-worth-recording/README.md) | [中文](./lessons/042-a-message-wal-has-two-positions-worth-recording/README.zh-CN.md) | 1 | — |
| 043 | [Which Cache Returned the Old Group Role?](./lessons/043-which-cache-returned-the-old-group-role/README.md) | [中文](./lessons/043-which-cache-returned-the-old-group-role/README.zh-CN.md) | 1 | — |
| 044 | [One Chat Screen, Three Different Kinds of State](./lessons/044-one-chat-screen-three-different-kinds-of-state/README.md) | [中文](./lessons/044-one-chat-screen-three-different-kinds-of-state/README.zh-CN.md) | 1 | — |
| 045 | [The Send ACK Arrived. Has PostgreSQL Committed the Message?](./lessons/045-the-send-ack-arrived-has-postgresql-committed-the/README.md) | [中文](./lessons/045-the-send-ack-arrived-has-postgresql-committed-the/README.zh-CN.md) | 1 | — |
| 046 | [Building a Four-Message Page When the Cache Starts at 104](./lessons/046-building-a-four-message-page-when-the-cache/README.md) | [中文](./lessons/046-building-a-four-message-page-when-the-cache/README.zh-CN.md) | 1 | — |
| 047 | [Why Deleting a Conversation Needs Its Own Sync Cursor](./lessons/047-why-deleting-a-conversation-needs-its-own-sync/README.md) | [中文](./lessons/047-why-deleting-a-conversation-needs-its-own-sync/README.zh-CN.md) | 1 | — |
| 048 | [Returning Unused Message Numbers After Another Node Has Leased a Range](./lessons/048-returning-unused-message-numbers-after-another-node-has/README.md) | [中文](./lessons/048-returning-unused-message-numbers-after-another-node-has/README.zh-CN.md) | 1 | — |
| 049 | [The Member Detail Updated. Why Is the Roster Still Stale?](./lessons/049-the-member-detail-updated-why-is-the-roster/README.md) | [中文](./lessons/049-the-member-detail-updated-why-is-the-roster/README.zh-CN.md) | 1 | — |

### Series 06 · Cluster Routing & Service Governance

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 050 | [One writer per conversation keeps sequence numbers meaningful](./lessons/050-one-writer-per-conversation-keeps-sequence-numbers-meaningful/README.md) | [中文](./lessons/050-one-writer-per-conversation-keeps-sequence-numbers-meaningful/README.zh-CN.md) | 1 | — |
| 051 | [A Pekko member joined the second site. Why are clients still using the first?](./lessons/051-a-pekko-member-joined-the-second-site-why/README.md) | [中文](./lessons/051-a-pekko-member-joined-the-second-site-why/README.zh-CN.md) | 1 | — |
| 052 | [Draining a gateway without losing track of in-flight messages](./lessons/052-draining-a-gateway-without-losing-track-of-in/README.md) | [中文](./lessons/052-draining-a-gateway-without-losing-track-of-in/README.zh-CN.md) | 1 | — |
| 053 | [Every node is Up. Where did the group-send method go?](./lessons/053-every-node-is-up-where-did-the-group/README.md) | [中文](./lessons/053-every-node-is-up-where-did-the-group/README.zh-CN.md) | 1 | — |
| 054 | [When can a freshly started chat cluster take traffic?](./lessons/054-when-can-a-freshly-started-chat-cluster-take/README.md) | [中文](./lessons/054-when-can-a-freshly-started-chat-cluster-take/README.zh-CN.md) | 1 | — |
| 055 | [Where should an RPC reply go after a new replica joins?](./lessons/055-where-should-an-rpc-reply-go-after-a/README.md) | [中文](./lessons/055-where-should-an-rpc-reply-go-after-a/README.zh-CN.md) | 1 | — |
| 056 | [What happens to the next task when a pooled actor fails?](./lessons/056-what-happens-to-the-next-task-when-a/README.md) | [中文](./lessons/056-what-happens-to-the-next-task-when-a/README.zh-CN.md) | 1 | — |
| 057 | [A group message has recipients. Its internal event has subscribers.](./lessons/057-a-group-message-has-recipients-its-internal-event/README.md) | [中文](./lessons/057-a-group-message-has-recipients-its-internal-event/README.zh-CN.md) | 1 | — |
| 058 | [Giving a phone and a desktop one shared operation quota](./lessons/058-giving-a-phone-and-a-desktop-one-shared/README.md) | [中文](./lessons/058-giving-a-phone-and-a-desktop-one-shared/README.zh-CN.md) | 1 | — |
| 059 | [The status page lost a row. Did the cluster lose a node?](./lessons/059-the-status-page-lost-a-row-did-the/README.md) | [中文](./lessons/059-the-status-page-lost-a-row-did-the/README.zh-CN.md) | 1 | — |
| 060 | [Testing both directions of a rolling actor-cluster upgrade](./lessons/060-testing-both-directions-of-a-rolling-actor-cluster/README.md) | [中文](./lessons/060-testing-both-directions-of-a-rolling-actor-cluster/README.zh-CN.md) | 1 | — |

### Series 07 · Production Architecture: Capacity, Fault Isolation & Recovery

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 061 | [What to measure while a chat cluster carries real traffic](./lessons/061-what-to-measure-while-a-chat-cluster-carries/README.md) | [中文](./lessons/061-what-to-measure-while-a-chat-cluster-carries/README.zh-CN.md) | 1 | — |
| 062 | [Following the references a disconnected client leaves behind](./lessons/062-following-the-references-a-disconnected-client-leaves-behind/README.md) | [中文](./lessons/062-following-the-references-a-disconnected-client-leaves-behind/README.zh-CN.md) | 1 | — |
| 063 | [Budgeting a JVM gateway for 100,000 connections](./lessons/063-budgeting-a-jvm-gateway-for-100-000-connections/README.md) | [中文](./lessons/063-budgeting-a-jvm-gateway-for-100-000-connections/README.zh-CN.md) | 1 | — |
| 064 | [Ten checks for a chat message that never arrived](./lessons/064-ten-checks-for-a-chat-message-that-never/README.md) | [中文](./lessons/064-ten-checks-for-a-chat-message-that-never/README.zh-CN.md) | 1 | — |
| 065 | [When an actor span disappears from a message trace](./lessons/065-when-an-actor-span-disappears-from-a-message/README.md) | [中文](./lessons/065-when-an-actor-span-disappears-from-a-message/README.zh-CN.md) | 1 | — |
| 066 | [Put gateway churn, mailbox waits and database writes on one timeline](./lessons/066-put-gateway-churn-mailbox-waits-and-database-writes/README.md) | [中文](./lessons/066-put-gateway-churn-mailbox-waits-and-database-writes/README.zh-CN.md) | 1 | — |
| 067 | [Three chat messages, four attempts and a success rate you can explain](./lessons/067-three-chat-messages-four-attempts-and-a-success/README.md) | [中文](./lessons/067-three-chat-messages-four-attempts-and-a-success/README.zh-CN.md) | 1 | — |
| 068 | [Where did the write wait? Timing an actor mailbox and a database pool](./lessons/068-where-did-the-write-wait-timing-an-actor/README.md) | [中文](./lessons/068-where-did-the-write-wait-timing-an-actor/README.zh-CN.md) | 1 | — |
| 069 | [The PostgreSQL connections a rolling deployment borrows twice](./lessons/069-the-postgresql-connections-a-rolling-deployment-borrows-twice/README.md) | [中文](./lessons/069-the-postgresql-connections-a-rolling-deployment-borrows-twice/README.zh-CN.md) | 1 | — |
| 070 | [Trace a missing chat message without searching its contents](./lessons/070-trace-a-missing-chat-message-without-searching-its/README.md) | [中文](./lessons/070-trace-a-missing-chat-message-without-searching-its/README.zh-CN.md) | 1 | — |
| 071 | [A two-account smoke test for chat recovery](./lessons/071-a-two-account-smoke-test-for-chat-recovery/README.md) | [中文](./lessons/071-a-two-account-smoke-test-for-chat-recovery/README.zh-CN.md) | 1 | — |
| 072 | [Losing a chat replica and losing its database are different recovery drills](./lessons/072-losing-a-chat-replica-and-losing-its-database/README.md) | [中文](./lessons/072-losing-a-chat-replica-and-losing-its-database/README.zh-CN.md) | 1 | — |
| 073 | [Give a pool sampler and a failed send different log destinations](./lessons/073-give-a-pool-sampler-and-a-failed-send/README.md) | [中文](./lessons/073-give-a-pool-sampler-and-a-failed-send/README.zh-CN.md) | 1 | — |
| 074 | [What a 200% login success rate tells you about a load report](./lessons/074-what-a-200-login-success-rate-tells-you/README.md) | [中文](./lessons/074-what-a-200-login-success-rate-tells-you/README.zh-CN.md) | 1 | — |
| 075 | [A rejected SDK call and a native crash need different evidence](./lessons/075-a-rejected-sdk-call-and-a-native-crash/README.md) | [中文](./lessons/075-a-rejected-sdk-call-and-a-native-crash/README.zh-CN.md) | 1 | — |

### Series 08 · Conversations & Multi-Device Sync

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 076 | [Which clock should a chat bubble trust?](./lessons/076-which-clock-should-a-chat-bubble-trust/README.md) | [中文](./lessons/076-which-clock-should-a-chat-bubble-trust/README.zh-CN.md) | 1 | — |
| 077 | [What happens to message 18 after someone edits it?](./lessons/077-what-happens-to-message-18-after-someone-edits/README.md) | [中文](./lessons/077-what-happens-to-message-18-after-someone-edits/README.zh-CN.md) | 1 | — |
| 078 | [Finding the missing conversation in a 500-member group](./lessons/078-finding-the-missing-conversation-in-a-500-member/README.md) | [中文](./lessons/078-finding-the-missing-conversation-in-a-500-member/README.zh-CN.md) | 1 | — |
| 079 | [When a short cache page hides older messages](./lessons/079-when-a-short-cache-page-hides-older-messages/README.md) | [中文](./lessons/079-when-a-short-cache-page-hides-older-messages/README.zh-CN.md) | 1 | — |
| 080 | [Keeping a group chat intact when its permanent ID arrives](./lessons/080-keeping-a-group-chat-intact-when-its-permanent/README.md) | [中文](./lessons/080-keeping-a-group-chat-intact-when-its-permanent/README.zh-CN.md) | 1 | — |
| 081 | [Three different lifetimes behind a chat composer](./lessons/081-three-different-lifetimes-behind-a-chat-composer/README.md) | [中文](./lessons/081-three-different-lifetimes-behind-a-chat-composer/README.zh-CN.md) | 1 | — |
| 082 | [Paging backward when every visible message is still pending](./lessons/082-paging-backward-when-every-visible-message-is-still/README.md) | [中文](./lessons/082-paging-backward-when-every-visible-message-is-still/README.zh-CN.md) | 1 | — |
| 083 | [Why a read receipt can disappear after a recall](./lessons/083-why-a-read-receipt-can-disappear-after-a/README.md) | [中文](./lessons/083-why-a-read-receipt-can-disappear-after-a/README.zh-CN.md) | 1 | — |
| 084 | [Clearing a photo cache, deleting local history and recalling a message](./lessons/084-clearing-a-photo-cache-deleting-local-history-and/README.md) | [中文](./lessons/084-clearing-a-photo-cache-deleting-local-history-and/README.zh-CN.md) | 1 | — |
| 085 | [A conversation comes back. How much history comes with it?](./lessons/085-a-conversation-comes-back-how-much-history-comes/README.md) | [中文](./lessons/085-a-conversation-comes-back-how-much-history-comes/README.zh-CN.md) | 1 | — |

### Series 09 · Cross-Platform SDK Architecture & Integration

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 086 | [One reconnect bug, four chat SDKs](./lessons/086-one-reconnect-bug-four-chat-sdks/README.md) | [中文](./lessons/086-one-reconnect-bug-four-chat-sdks/README.zh-CN.md) | 1 | — |
| 087 | [Why does another chat's traffic slow down my typing?](./lessons/087-why-does-another-chat-s-traffic-slow-down/README.md) | [中文](./lessons/087-why-does-another-chat-s-traffic-slow-down/README.zh-CN.md) | 1 | — |
| 088 | [An unread badge you can keep when you replace the UI](./lessons/088-an-unread-badge-you-can-keep-when-you/README.md) | [中文](./lessons/088-an-unread-badge-you-can-keep-when-you/README.zh-CN.md) | 1 | — |
| 089 | [The Android reconnect crash hiding in a completion callback](./lessons/089-the-android-reconnect-crash-hiding-in-a-completion/README.md) | [中文](./lessons/089-the-android-reconnect-crash-hiding-in-a-completion/README.zh-CN.md) | 1 | — |
| 090 | [A cold start has two clocks in a chat app](./lessons/090-a-cold-start-has-two-clocks-in-a/README.md) | [中文](./lessons/090-a-cold-start-has-two-clocks-in-a/README.zh-CN.md) | 1 | — |
| 091 | [The same native SDK works on a phone and fails in an emulator](./lessons/091-the-same-native-sdk-works-on-a-phone/README.md) | [中文](./lessons/091-the-same-native-sdk-works-on-a-phone/README.zh-CN.md) | 1 | — |
| 092 | [A two-account smoke test for the first real chat message](./lessons/092-a-two-account-smoke-test-for-the-first/README.md) | [中文](./lessons/092-a-two-account-smoke-test-for-the-first/README.zh-CN.md) | 1 | — |
| 093 | [The translation arrived. A timestamp broke the JavaScript result.](./lessons/093-the-translation-arrived-a-timestamp-broke-the-javascript/README.md) | [中文](./lessons/093-the-translation-arrived-a-timestamp-broke-the-javascript/README.zh-CN.md) | 1 | — |
| 094 | [Who frees the group name in a Flutter FFI snapshot?](./lessons/094-who-frees-the-group-name-in-a-flutter/README.md) | [中文](./lessons/094-who-frees-the-group-name-in-a-flutter/README.zh-CN.md) | 1 | — |
| 095 | [The contact saved correctly. Why did the next screen close?](./lessons/095-the-contact-saved-correctly-why-did-the-next/README.md) | [中文](./lessons/095-the-contact-saved-correctly-why-did-the-next/README.zh-CN.md) | 1 | — |
| 096 | [A Java Future returned true for a recall that never left the client](./lessons/096-a-java-future-returned-true-for-a-recall/README.md) | [中文](./lessons/096-a-java-future-returned-true-for-a-recall/README.zh-CN.md) | 1 | — |
| 097 | [A recall error should survive a language switch](./lessons/097-a-recall-error-should-survive-a-language-switch/README.md) | [中文](./lessons/097-a-recall-error-should-survive-a-language-switch/README.zh-CN.md) | 1 | — |
| 098 | [Which native SDK did the app load if both builds have the same version?](./lessons/098-which-native-sdk-did-the-app-load-if/README.md) | [中文](./lessons/098-which-native-sdk-did-the-app-load-if/README.zh-CN.md) | 1 | — |

### Series 10 · End-to-End Encryption (E2EE) & Key Lifecycle

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 099 | [Where does a chat message become readable?](./lessons/06-where-does-a-chat-message-become-readable/README.md) | [中文](./lessons/06-where-does-a-chat-message-become-readable/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-06-where-does-a-chat-message-become-readable-tls-vs-e2ee-3nm7) |
| 100 | [Two conversations with the same person need different histories](./lessons/07-two-conversations-with-the-same-person-need-different/README.md) | [中文](./lessons/07-two-conversations-with-the-same-person-need-different/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-07-two-conversations-with-the-same-person-need-different-histories-32m7) |
| 101 | [When Android can read its own ciphertext but iOS cannot](./lessons/08-when-android-can-read-its-own-ciphertext-but/README.md) | [中文](./lessons/08-when-android-can-read-its-own-ciphertext-but/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-08-when-android-can-read-its-own-ciphertext-but-ios-cannot-30ee) |
| 102 | [Resuming an encrypted video at the right byte](./lessons/09-resuming-an-encrypted-video-at-the-right-byte/README.md) | [中文](./lessons/09-resuming-an-encrypted-video-at-the-right-byte/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-09-resuming-an-encrypted-video-at-the-right-byte-5f31) |
| 103 | [Who writes the lock-screen preview of an encrypted message?](./lessons/10-who-writes-the-lock-screen-preview-of-an/README.md) | [中文](./lessons/10-who-writes-the-lock-screen-preview-of-an/README.zh-CN.md) | 1 | [Read](https://dev.to/astroim/im-reliability-10-who-writes-the-lock-screen-preview-of-an-encrypted-message-50m8) |
| 104 | [Turning a Double Ratchet claim into an acceptance test](./lessons/104-turning-a-double-ratchet-claim-into-an-acceptance/README.md) | [中文](./lessons/104-turning-a-double-ratchet-claim-into-an-acceptance/README.zh-CN.md) | 1 | — |
| 105 | [How to tell whether an encrypted session survived a restart](./lessons/105-how-to-tell-whether-an-encrypted-session-survived/README.md) | [中文](./lessons/105-how-to-tell-whether-an-encrypted-session-survived/README.zh-CN.md) | 1 | — |

### Series 11 · Notification Center & Offline Push

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 106 | [Why a dismissed chat alert needs a database row](./lessons/106-why-a-dismissed-chat-alert-needs-a-database/README.md) | [中文](./lessons/106-why-a-dismissed-chat-alert-needs-a-database/README.zh-CN.md) | 1 | — |
| 107 | [A friend request takes two routes through a chat client](./lessons/107-a-friend-request-takes-two-routes-through-a/README.md) | [中文](./lessons/107-a-friend-request-takes-two-routes-through-a/README.zh-CN.md) | 1 | — |
| 108 | [How many devices received your system announcement?](./lessons/108-how-many-devices-received-your-system-announcement/README.md) | [中文](./lessons/108-how-many-devices-received-your-system-announcement/README.zh-CN.md) | 1 | — |
| 109 | [Three IDs behind a friend request](./lessons/109-three-ids-behind-a-friend-request/README.md) | [中文](./lessons/109-three-ids-behind-a-friend-request/README.zh-CN.md) | 1 | — |
| 110 | [The push registration left behind after an account switch](./lessons/110-the-push-registration-left-behind-after-an-account/README.md) | [中文](./lessons/110-the-push-registration-left-behind-after-an-account/README.zh-CN.md) | 1 | — |
| 111 | [What a muted group actually does to an offline push](./lessons/111-what-a-muted-group-actually-does-to-an/README.md) | [中文](./lessons/111-what-a-muted-group-actually-does-to-an/README.zh-CN.md) | 1 | — |
| 112 | [Opening one mention should leave the next one unread](./lessons/112-opening-one-mention-should-leave-the-next-one/README.md) | [中文](./lessons/112-opening-one-mention-should-leave-the-next-one/README.zh-CN.md) | 1 | — |

### Series 12 · Identity, Privacy & Content Governance

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 113 | [Keeping a WebSocket gateway available during a reconnect surge](./lessons/113-keeping-a-websocket-gateway-available-during-a-reconnect/README.md) | [中文](./lessons/113-keeping-a-websocket-gateway-available-during-a-reconnect/README.zh-CN.md) | 1 | — |
| 114 | [Reserving an SMS send before it costs money](./lessons/114-reserving-an-sms-send-before-it-costs-money/README.md) | [中文](./lessons/114-reserving-an-sms-send-before-it-costs-money/README.zh-CN.md) | 1 | — |
| 115 | [A busy group chat should still let you reach the Report button](./lessons/115-a-busy-group-chat-should-still-let-you/README.md) | [中文](./lessons/115-a-busy-group-chat-should-still-let-you/README.zh-CN.md) | 1 | — |
| 116 | [How a moderation recall reaches the phone that was offline](./lessons/116-how-a-moderation-recall-reaches-the-phone-that/README.md) | [中文](./lessons/116-how-a-moderation-recall-reaches-the-phone-that/README.zh-CN.md) | 1 | — |
| 117 | [Signing out a lost device takes more than rotating a password](./lessons/117-signing-out-a-lost-device-takes-more-than/README.md) | [中文](./lessons/117-signing-out-a-lost-device-takes-more-than/README.zh-CN.md) | 1 | — |
| 118 | [Who gets to see the green dot?](./lessons/118-who-gets-to-see-the-green-dot/README.md) | [中文](./lessons/118-who-gets-to-see-the-green-dot/README.zh-CN.md) | 1 | — |
| 119 | [What happens to chat latency when the keyword list changes?](./lessons/119-what-happens-to-chat-latency-when-the-keyword/README.md) | [中文](./lessons/119-what-happens-to-chat-latency-when-the-keyword/README.zh-CN.md) | 1 | — |
| 120 | [Two accounts choose the same password. How does sign-in find the right hash?](./lessons/120-two-accounts-choose-the-same-password-how-does/README.md) | [中文](./lessons/120-two-accounts-choose-the-same-password-how-does/README.zh-CN.md) | 1 | — |
| 121 | [A moderator lifted the mute. Why is the next message still rejected?](./lessons/121-a-moderator-lifted-the-mute-why-is-the/README.md) | [中文](./lessons/121-a-moderator-lifted-the-mute-why-is-the/README.zh-CN.md) | 1 | — |
| 122 | [What happens to a group message after its author closes their account?](./lessons/122-what-happens-to-a-group-message-after-its/README.md) | [中文](./lessons/122-what-happens-to-a-group-message-after-its/README.zh-CN.md) | 1 | — |
| 123 | [Why a contact can still see you after you remove them](./lessons/123-why-a-contact-can-still-see-you-after/README.md) | [中文](./lessons/123-why-a-contact-can-still-see-you-after/README.zh-CN.md) | 1 | — |
| 124 | [The tag exists. Why is it missing from the contact?](./lessons/124-the-tag-exists-why-is-it-missing-from/README.md) | [中文](./lessons/124-the-tag-exists-why-is-it-missing-from/README.zh-CN.md) | 1 | — |
| 125 | [Where friends-only messaging takes effect](./lessons/125-where-friends-only-messaging-takes-effect/README.md) | [中文](./lessons/125-where-friends-only-messaging-takes-effect/README.zh-CN.md) | 1 | — |

### Series 13 · Groups, Communities & Channels

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 126 | [Who gets the on-call channel after a shift change?](./lessons/126-who-gets-the-on-call-channel-after-a/README.md) | [中文](./lessons/126-who-gets-the-on-call-channel-after-a/README.zh-CN.md) | 1 | — |
| 127 | [Letting a visitor read a community before joining](./lessons/127-letting-a-visitor-read-a-community-before-joining/README.md) | [中文](./lessons/127-letting-a-visitor-read-a-community-before-joining/README.zh-CN.md) | 1 | — |
| 128 | [Why a platform administrator could sign in but could not list communities](./lessons/128-why-a-platform-administrator-could-sign-in-but/README.md) | [中文](./lessons/128-why-a-platform-administrator-could-sign-in-but/README.zh-CN.md) | 1 | — |
| 129 | [The old QR code still opens a page. Is the invitation valid?](./lessons/129-the-old-qr-code-still-opens-a-page/README.md) | [中文](./lessons/129-the-old-qr-code-still-opens-a-page/README.zh-CN.md) | 1 | — |
| 130 | [One group for two taps on Create](./lessons/130-one-group-for-two-taps-on-create/README.md) | [中文](./lessons/130-one-group-for-two-taps-on-create/README.zh-CN.md) | 1 | — |
| 131 | [Why an online count of 200 can yield a roster of 195](./lessons/131-why-an-online-count-of-200-can-yield/README.md) | [中文](./lessons/131-why-an-online-count-of-200-can-yield/README.zh-CN.md) | 1 | — |
| 132 | [The hundredth eligible reader changes how a channel delivers messages](./lessons/132-the-hundredth-eligible-reader-changes-how-a-channel/README.md) | [中文](./lessons/132-the-hundredth-eligible-reader-changes-how-a-channel/README.zh-CN.md) | 1 | — |
| 133 | [A channel can be visible, readable and closed to new messages](./lessons/133-a-channel-can-be-visible-readable-and-closed/README.md) | [中文](./lessons/133-a-channel-can-be-visible-readable-and-closed/README.zh-CN.md) | 1 | — |
| 134 | [What happens to an open form when a community is disabled?](./lessons/134-what-happens-to-an-open-form-when-a/README.md) | [中文](./lessons/134-what-happens-to-an-open-form-when-a/README.zh-CN.md) | 1 | — |
| 135 | [Updating a member directory when people keep joining and leaving](./lessons/135-updating-a-member-directory-when-people-keep-joining/README.md) | [中文](./lessons/135-updating-a-member-directory-when-people-keep-joining/README.zh-CN.md) | 1 | — |
| 136 | [Two messages, one millisecond and a missing search result](./lessons/136-two-messages-one-millisecond-and-a-missing-search/README.md) | [中文](./lessons/136-two-messages-one-millisecond-and-a-missing-search/README.zh-CN.md) | 1 | — |
| 137 | [A read receipt should clear the right badge on the right device](./lessons/137-a-read-receipt-should-clear-the-right-badge/README.md) | [中文](./lessons/137-a-read-receipt-should-clear-the-right-badge/README.zh-CN.md) | 1 | — |
| 138 | [Closing a discussion while a comment is in flight](./lessons/138-closing-a-discussion-while-a-comment-is-in/README.md) | [中文](./lessons/138-closing-a-discussion-while-a-comment-is-in/README.zh-CN.md) | 1 | — |

### Series 14 · Rich Media & Real-Time Audio/Video

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 139 | [A two-second voice note from the microphone to the other phone](./lessons/139-a-two-second-voice-note-from-the-microphone/README.md) | [中文](./lessons/139-a-two-second-voice-note-from-the-microphone/README.zh-CN.md) | 1 | — |
| 140 | [Leaving a voice room takes two exits](./lessons/140-leaving-a-voice-room-takes-two-exits/README.md) | [中文](./lessons/140-leaving-a-voice-room-takes-two-exits/README.zh-CN.md) | 1 | — |
| 141 | [When a phone and a laptop answer the same call](./lessons/141-when-a-phone-and-a-laptop-answer-the/README.md) | [中文](./lessons/141-when-a-phone-and-a-laptop-answer-the/README.zh-CN.md) | 1 | — |
| 142 | [When the file picker accepts a file the server will reject](./lessons/142-when-the-file-picker-accepts-a-file-the/README.md) | [中文](./lessons/142-when-the-file-picker-accepts-a-file-the/README.zh-CN.md) | 1 | — |
| 143 | [Change the RTC provider between the two credential requests](./lessons/143-change-the-rtc-provider-between-the-two-credential/README.md) | [中文](./lessons/143-change-the-rtc-provider-between-the-two-credential/README.zh-CN.md) | 1 | — |
| 144 | [What the Save button can promise at 100 percent](./lessons/144-what-the-save-button-can-promise-at-100/README.md) | [中文](./lessons/144-what-the-save-button-can-promise-at-100/README.zh-CN.md) | 1 | — |
| 145 | [Why the attachment's URL can exist before the attachment does](./lessons/145-why-the-attachment-s-url-can-exist-before/README.md) | [中文](./lessons/145-why-the-attachment-s-url-can-exist-before/README.zh-CN.md) | 1 | — |
| 146 | [A storage test that catches a bucket you can write to but cannot clean up](./lessons/146-a-storage-test-that-catches-a-bucket-you/README.md) | [中文](./lessons/146-a-storage-test-that-catches-a-bucket-you/README.zh-CN.md) | 1 | — |
| 147 | [Who owns a microphone stream that arrives after Leave?](./lessons/147-who-owns-a-microphone-stream-that-arrives-after/README.md) | [中文](./lessons/147-who-owns-a-microphone-stream-that-arrives-after/README.zh-CN.md) | 1 | — |
| 148 | [How three minutes of conversation become one chat message](./lessons/148-how-three-minutes-of-conversation-become-one-chat/README.md) | [中文](./lessons/148-how-three-minutes-of-conversation-become-one-chat/README.zh-CN.md) | 1 | — |

### Series 15 · AI Chat Assistant Architecture

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 149 | [Which message owns a late translation?](./lessons/149-which-message-owns-a-late-translation/README.md) | [中文](./lessons/149-which-message-owns-a-late-translation/README.zh-CN.md) | 1 | — |
| 150 | [What happens to an agent reply when the phone disconnects?](./lessons/150-what-happens-to-an-agent-reply-when-the/README.md) | [中文](./lessons/150-what-happens-to-an-agent-reply-when-the/README.zh-CN.md) | 2 | — |
| 151 | [Why does the assistant call itself the librarian in only one channel?](./lessons/151-why-does-the-assistant-call-itself-the-librarian/README.md) | [中文](./lessons/151-why-does-the-assistant-call-itself-the-librarian/README.zh-CN.md) | 1 | — |
| 152 | [Chat works, so why can't the same app summarize a paragraph?](./lessons/152-chat-works-so-why-can-t-the-same/README.md) | [中文](./lessons/152-chat-works-so-why-can-t-the-same/README.zh-CN.md) | 1 | — |
| 153 | [Where should a persona reminder go in a five-message conversation?](./lessons/153-where-should-a-persona-reminder-go-in-a/README.md) | [中文](./lessons/153-where-should-a-persona-reminder-go-in-a/README.zh-CN.md) | 1 | — |
| 154 | [What should “clear my memory” remove from a shared lunch plan?](./lessons/154-what-should-clear-my-memory-remove-from-a/README.md) | [中文](./lessons/154-what-should-clear-my-memory-remove-from-a/README.zh-CN.md) | 1 | — |
| 155 | [The fourth sentence belongs in the third bubble](./lessons/155-the-fourth-sentence-belongs-in-the-third-bubble/README.md) | [中文](./lessons/155-the-fourth-sentence-belongs-in-the-third-bubble/README.zh-CN.md) | 1 | — |
| 156 | [A channel draft can parse successfully and still be impossible to create](./lessons/156-a-channel-draft-can-parse-successfully-and-still/README.md) | [中文](./lessons/156-a-channel-draft-can-parse-successfully-and-still/README.zh-CN.md) | 1 | — |
| 157 | [A three-item unread summary needs a source for every decision](./lessons/157-a-three-item-unread-summary-needs-a-source/README.md) | [中文](./lessons/157-a-three-item-unread-summary-needs-a-source/README.zh-CN.md) | 1 | — |
| 158 | [A phone takes over an agent session. Can the desktop's old approval still run?](./lessons/158-a-phone-takes-over-an-agent-session-can/README.md) | [中文](./lessons/158-a-phone-takes-over-an-agent-session-can/README.zh-CN.md) | 1 | — |

### Series 16 · Self-Hosting, Multi-Tenancy & Commercial Delivery

| # | Lesson (English) | 中文原版 | Diagrams | DEV.to |
| :---: | :--- | :---: | :---: | :---: |
| 159 | [What does it cost to own an IM service for three years?](./lessons/159-what-does-it-cost-to-own-an-im/README.md) | [中文](./lessons/159-what-does-it-cost-to-own-an-im/README.zh-CN.md) | 1 | — |
| 160 | [An acceptance test for messaging on an isolated network](./lessons/160-an-acceptance-test-for-messaging-on-an-isolated/README.md) | [中文](./lessons/160-an-acceptance-test-for-messaging-on-an-isolated/README.zh-CN.md) | 1 | — |
| 161 | [Testing a chat app before a mainland China store submission](./lessons/161-testing-a-chat-app-before-a-mainland-china/README.md) | [中文](./lessons/161-testing-a-chat-app-before-a-mainland-china/README.zh-CN.md) | 1 | — |
| 162 | [What an offline license can tell a self-hosted service](./lessons/162-what-an-offline-license-can-tell-a-self/README.md) | [中文](./lessons/162-what-an-offline-license-can-tell-a-self/README.zh-CN.md) | 1 | — |
| 163 | [Testing configuration isolation between two apps on the same IM service](./lessons/163-testing-configuration-isolation-between-two-apps-on-the/README.md) | [中文](./lessons/163-testing-configuration-isolation-between-two-apps-on-the/README.zh-CN.md) | 1 | — |
| 164 | [The customer renewed. Which license is the installation using?](./lessons/164-the-customer-renewed-which-license-is-the-installation/README.md) | [中文](./lessons/164-the-customer-renewed-which-license-is-the-installation/README.zh-CN.md) | 1 | — |
| 165 | [Rolling back one messaging service when its health check is green](./lessons/165-rolling-back-one-messaging-service-when-its-health/README.md) | [中文](./lessons/165-rolling-back-one-messaging-service-when-its-health/README.zh-CN.md) | 1 | — |
| 166 | [One target schema, two paths to get there](./lessons/166-one-target-schema-two-paths-to-get-there/README.md) | [中文](./lessons/166-one-target-schema-two-paths-to-get-there/README.zh-CN.md) | 1 | — |
| 167 | [Creating app B while an administrator is still editing app A](./lessons/167-creating-app-b-while-an-administrator-is-still/README.md) | [中文](./lessons/167-creating-app-b-while-an-administrator-is-still/README.zh-CN.md) | 1 | — |
| 168 | [How many calls does one page of relationship counts need?](./lessons/168-how-many-calls-does-one-page-of-relationship/README.md) | [中文](./lessons/168-how-many-calls-does-one-page-of-relationship/README.zh-CN.md) | 1 | — |

---

## About AstroIM

**AstroIM** is a self-hosted, industrial-grade IM infrastructure engineered for strict message ordering, cross-platform E2EE, weak-network resilience, and predictable private-deployment TCO.

Explore architecture guides, deployment docs, and live demos at **[astro-talk.org](https://astro-talk.org/)**.
