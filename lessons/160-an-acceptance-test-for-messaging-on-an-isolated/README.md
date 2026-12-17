# An acceptance test for messaging on an isolated network

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![An acceptance test for messaging on an isolated network](./assets/cover-16x9.jpg)

A chat client can open a conversation on the office network and still fail on its first day inside an isolated installation. An avatar might live on a public CDN, the license check might require internet access, or a suspended phone might depend on a public push service. Test the user's whole journey with public egress disabled, starting with a clean client. A previously populated cache makes a poor witness.

## Walk the network boundary

Bring install packages, container images, fonts and license material into the site's approved distribution path. On a representative client, sign in, open a group, send a file, preview it, disconnect and reconnect. Observe both DNS requests and outbound connections during the exercise. Record which step caused any unexpected traffic and where the asset or service should live.

APNs and public Android push services are unreachable in the fully isolated case. Test an internal connection on the intended managed device with the app in the background. Record the OS, device policy and actual notification behavior. An always-running desktop tray client and a suspended mobile app can give very different results.

![Internal clients, local messaging services and an independently controlled audit archive](./assets/diagram-1.png)

## Follow one message through recall

Use an invented message and have the sender recall it. In the example design, the business view reflects the recall while an asynchronous queue carries the original event and the recall event to an independently controlled archive. An authorized auditor should be able to connect those two events using the message identifier. Exercise a temporary interruption in archiving and verify what is buffered and subsequently reconciled.

For a site that calls for append-only or WORM storage, examine who can change retention settings, who administers the live cluster and who can export an audit record. Use the site's approved retention period and field list when judging the export. Keeping a second copy under the same broad administrator privileges would leave an important part of the design untested.

## Check the actual client and database combination

Trace encryption separately at the gateway, in the local message database and in server-side object storage. One candidate profile uses TLS 1.3. Another calls for a TLCP gateway and SM2, SM3 and SM4 support. Record the negotiated profile and key custody for the installation being reviewed. A successful handshake says little about an attachment at rest.

Finish by disabling a test identity in the enterprise directory. Time session termination, try to refresh the session and check the fate of cached messages, including on a device that was offline. Repeat the messaging and archive checks on the target CPU, operating system and database combination. These observations give the customer concrete evidence against its acceptance criteria.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
