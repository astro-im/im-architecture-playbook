# What happens to an open form when a community is disabled?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What happens to an open form when a community is disabled?](./assets-en/cover-16x9.jpg)

A user is one click away from creating a community. Meanwhile an administrator disables the topic the user selected. Elsewhere, a member has an old invitation to a community that has itself been disabled. Both users have a page on screen that was valid when it loaded. One has an invalid choice on a form. The other has a destination that can no longer accept new activity.

## A topic can disappear between selection and confirmation

In a web acceptance check for AstroIM, the creator selected an enabled topic and paused on the confirmation screen. An administrator disabled the topic. On submission the service returned a specific “community topic disabled” result. The form became usable again, and going back preserved the community name and description. A database check found no newly created community with that name. Existing communities kept the historical topic label even though new communities could no longer select it.

That test has a definitive service response. A timeout after submission presents a different recovery problem because creation may already have succeeded. Consult the user's joined-community list before inviting them to submit again. A spinner or a missing acknowledgement cannot settle the persistence question.

![Disabled topic during creation and disabled community on existing pages](./assets-en/diagram-1.png)

## Keep the old invitation and conversation intelligible

For an entirely disabled community, a new visit through an old link can display the disabled status as soon as community details arrive. An invitation page that already knows the status can stop a join before sending a request. If the state changes during submission, present the specific reason returned by the service. The discovery page dropping a community from its results says little about what happens to somebody holding an invitation.

Someone already in a text channel has context worth preserving. When refreshed details or a rejected send reveal the disabled state, the web page stays in place and closes the composer. Existing conversation history remains available under its own read rules. Clearing sidebar entries based on appearance would risk removing unrelated rows, particularly where a row lacks a community identifier.

The web records cover the topic change during creation and the disabled-community behavior for existing entry points and pages. To reproduce them, record the changed object's ID, whether submission was actually sent, the stored result and the page left on screen. Running those interleavings on an installed application still requires acceptance evidence from that client.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
