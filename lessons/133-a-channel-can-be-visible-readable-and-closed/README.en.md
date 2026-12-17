# A channel can be visible, readable and closed to new messages

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A channel can be visible, readable and closed to new messages](./assets-en/cover-16x9.jpg)

An engineer opens Announcements, reads yesterday's notice and gets a permission error when replying. Is the channel broken? Start by asking what the engineer was entitled to do at each step. A role intended for readers should produce exactly that sequence of outcomes, even when an old client still shows an active composer.

## Ask three questions of the service

AstroIM maps channel entry to view_channel, history and catch-up reads to view_history, and sending to send_message. A private channel also requires an allowed community role for admission. A legacy personal grant by itself does not satisfy that rule. The send path must also account for whether the member is currently muted. Each service entry point has enough context to decide its own action, and the client can use the result to explain what happened.

Creation date matters when comparing communities. Ordinary members of newly created communities receive history access by default. Older communities retain their own settings. If the same user reads an announcement in one community and cannot read it in another, record the initial role and channel overrides in both before drawing a conclusion. Otherwise a comparison that appears to test a client upgrade can end up measuring two different policies.

![Channel entry, history access and posting permission checks](./assets-en/diagram-1.png)

## Make one action differ at a time

Set up a public announcement channel with one reader and one contributor. Give both accounts history access and grant sending only to the contributor. Reload the directory on both, open the same announcement and try posting the same harmless test phrase. Record each response and inspect the resulting history. The reader may still be able to press Send on a stale page. The accepted write and resulting message count tell you what actually happened.

Leave the contributor's page open and revoke sending. Try the same action again, then repeat with a mute as the only changed condition. For private-channel admission, compare a refreshed directory with a previously saved entry after removing the allowed role. An unauthorized user should get consistent admission outcomes from both.

Two-account development checks covered public history access, role-based admission to private channels and selected channel management operations. The read-only sender, newly muted sender and open page after revocation remain distinct acceptance cases for the target deployment. Saving the role, community vintage, channel override and server response with each test makes those cases reproducible.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
