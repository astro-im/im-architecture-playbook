# Chat works, so why can't the same app summarize a paragraph?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Chat works, so why can't the same app summarize a paragraph?](./assets-en/cover-16x9.jpg)

Send “The review moved to Thursday” to a chat assistant and it replies. Submit the same sentence for a summary and the app reports that no model route is available. The text and user are identical. The useful difference is the operation the caller requested. A summary may never have reached a model in the first place.

## Follow the skill to the provider

A chat skill preserves conversation turns. A summary skill assembles material to condense. A rewrite skill needs to preserve meaning while changing the wording. Each constructs a different input, even when its visible text starts out the same. Keeping the skill type in the server's routing record makes it possible to explain why the summary template was selected and which route, if any, could serve it.

AstroIM's `AiService` considers enabled routes for the current application. When an adapter registry is present, it skips providers without a corresponding adapter. An eligible route explicitly bound to the requested skill wins when encountered. A route with no skill binding is eligible as a fallback. Finding that fallback early is a reason to remember it and continue scanning. Returning it immediately could hide a dedicated route later in the list.

![Selection of an eligible model route for a requested skill](./assets-en/diagram-1.png)

## Run the selector with three routes

Set up a general route first, a chat-only route second and a summary-only route third. Give all three supported providers. A summary request should choose the third route even though the first could serve as fallback. A chat request should choose the second. A rewrite, with no dedicated binding in this configuration, can use the first.

Disable the summary route and run the same summary request again. The general route should now win. Disable that too and the remaining chat-only binding cannot serve the summary. The selector returns a business error indicating that no route was found. In a separate case, leave a matching route enabled but omit its adapter from an active registry. That exercises the eligibility check before skill preference.

Each of these cases can stop at the route decision. Record the skill, candidate configuration and selected route or error. A provider timeout belongs to a later stage with a selected destination. Changing the summary prompt cannot repair an empty set of eligible routes, and a successful selection tells you nothing yet about the summary's accuracy.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
