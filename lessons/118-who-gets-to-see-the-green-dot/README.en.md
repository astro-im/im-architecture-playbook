# Who gets to see the green dot?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Who gets to see the green dot?](./assets-en/cover-16x9.jpg)

Maya sends a message from her laptop. A friend opens their contact list and sees her as offline. Both observations can be correct. The gateway knows about Maya's connections. Her friend receives a presence result filtered through the visibility policy Maya chose. A group member looking at the same person uses a third query, with a different permission check.

## Count transitions across devices

Suppose Maya signs in on her phone, adds a laptop, and later closes the phone app. To her friends she has been continuously online. Only the first connection and the last disconnection can change that presence bit. Before sending either event, the contact service checks visibility and blocking rules, then targets friends who are currently connected.

A friend who misses the event can request a snapshot when reopening the page or reconnecting. With presence hidden, the friend query returns offline and an empty region. A batch request must enforce that rule for each target individually. Mixing one visible contact with one hidden contact makes a better regression test than querying two visible accounts. Web and mobile use the same persisted setting, and a failed save should restore the previous switch position.

![Presence visibility for friends and group members](./assets-en/diagram-1.png)

## Give a group its own roster

The web group-member view first checks whether the viewer belongs to that group. A fellow member can be eligible for this query without being a friend. Keep results scoped to the selected group so that a late response from the previous room cannot populate the new roster. If the viewer loses connectivity, retain member names and represent status as unknown. A failed lookup says something about the lookup itself.

## Test a missed event deliberately

Use a visible friend pair. Connect two devices for one user and close them one at a time. Expect one transition to online and one to offline. Disconnect the observer during the last transition and reopen the page to exercise snapshot repair. Next, enable hiding and read presence again. Changing the privacy setting carries no promise of an immediate corrective push.

The recorded Android acceptance covered presence events and hiding. Separate web tests used four accounts and two groups to check roster access and isolation. Those results support the specific friend and group views described here. An API for subscribing to arbitrary accounts' presence is outside their scope.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
