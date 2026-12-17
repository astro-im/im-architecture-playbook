# The tag exists. Why is it missing from the contact?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The tag exists. Why is it missing from the contact?](./assets-en/cover-16x9.jpg)

A contact already has a “Teammate” tag. You add “Coworker” in the web editor and press Save. An error appears, yet “Coworker” is visible in the tag directory. Retrying by blindly creating the tag again would repeat the part of the operation that succeeded. The editor needs to recover the part that failed.

## Follow the two writes

The web dialog resolves entered names against the current user's directory and creates any missing entries. Once it has the identifiers, it submits the entire desired set for the contact in one `setContactTags` call. For this edit, that set contains the IDs of both “Teammate” and “Colleague.” Sending only the newly created ID would remove the existing assignment because the operation replaces the set.

The directory and the assignment have separate lifetimes. If creation succeeds and assignment fails, “Coworker” exists for future use while the contact still has only “Team.” Keep the dialog open with both input chips intact and explain that saving the assignment failed. On a user-initiated retry, resolve the names again, reuse the existing ID and submit the full set. Once the binding succeeds, reread the contact and close the dialog.

![Creating a tag and replacing a contact's tag set](./assets-en/diagram-1.png)

## Check empty, invalid and interrupted saves

An explicitly empty set means remove all tags from this contact. An identifier that is nonpositive, missing or owned by someone else should fail validation and preserve the previous set. Try an edit where the target ceases to be a friend before saving. Reread the contact where the viewer still has permission and inspect the operation outcome. That distinguishes an authorization change from an empty selection.

An acceptance test can make the second write fail once while allowing the directory create to succeed. Count directory entries, inspect the retained chips, restore the binding service and click Save again. Also cancel before saving and try a second click while a save is pending. Cancel should issue no write and an in-progress save should suppress a duplicate.

The protocol, backend, both SDKs and web implementation reached the development branch, with web tag tests recorded as passing. Saving in an authenticated browser, refreshing and reading the result back still require end-to-end acceptance on the web contact-profile page.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
