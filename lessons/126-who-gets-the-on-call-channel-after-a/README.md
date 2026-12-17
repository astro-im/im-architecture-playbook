# Who gets the on-call channel after a shift change?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Who gets the on-call channel after a shift change?](./assets/cover-16x9.jpg)

A public engineering community has a lobby, a members' announcement channel and a private room for the on-call team. On Friday, Lee hands the pager to Morgan. Both are ordinary members of the same community, and both still need their other roles on Monday. What should the administrator change to hand over access to the private room?

## Give the role to the person on duty

AstroIM assigns roles to people within a community. The private channel identifies which of those roles it admits. An administrator can add the on-call role to Morgan while preserving Morgan's other roles. When Lee loses the on-call role, check whether any of Lee's remaining roles also grant access. The outcome depends on that combination.

A sidebar category serves a different purpose. Move the on-call room from Operations to Engineering and it changes position in the directory. Nobody has taken a shift or handed one over. Treating a category move as a permission change would make routine sidebar housekeeping surprisingly powerful. The community's public status likewise describes the outer community. Individual private channels still have their own audience.

![Community roles and private-channel access during an on-call handover](./assets/diagram-1.png)

## Check the two doors into the room

Give Lee a bookmark while the shift is active. After the handover, reload the directory and follow the bookmark. Directory discovery and direct entry use the same role decision. An older personal grant on its own no longer admits someone through either route. Keep one other on-call member in the fixture to catch a change that accidentally removes the channel for everyone.

Once a member can enter, ask separately whether they can read history, post a message or change the channel configuration. Entering the room answers only the first question. A test matrix with a visitor, a member, an on-call engineer and an administrator makes it possible to name the exact operation that changed.

In a two-account development check, an ordinary member could list a public channel and read history. Editing became available after the member received the administrator role and was denied again after revocation. The private-channel check also distinguished a legacy personal grant from an allowed role. Those observations cover specific transitions. Role precedence, posting combinations and creating public or private communities through the administrative interface each need their own acceptance cases.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
