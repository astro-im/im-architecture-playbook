# A channel draft can parse successfully and still be impossible to create

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A channel draft can parse successfully and still be impossible to create](./assets-en/cover-16x9.jpg)

Ask an assistant to organize a reading community and it might answer, “Everything is ready,” followed by a proposed list of groups and channels. At that instant an administrator has received a suggestion. The user still needs to know which names were recognized, whether the proposal is valid and what will happen if they accept it.

## Extract a candidate before interpreting it

AstroIM's `UniverseBootstrapSkill` assembles a single-task request for a community draft. Its extractor first looks for a fenced JSON block. That lets a model put a friendly introduction above the object without making the introduction part of the data. If there is no suitable fence, the extractor also accepts the entire trimmed response when it begins and ends with braces. Empty input or ordinary explanatory prose produces an empty candidate.

The output of that step is a string. Even a response enclosed in matching outer braces can contain invalid JSON. A strict parser can distinguish invalid syntax from an object that can be inspected. Field validation can then distinguish a missing channel name from a value with the wrong type. An object containing two channels with the same name introduces yet another question. The product needs a conflict policy that an administrator can see and act on.

![Candidate extraction, validation and review of a channel draft](./assets-en/diagram-1.png)

## Put three replies through one entry point

First, offer a fenced object with a community name, a group and a named channel. The extractor should return the object text for parsing, validation and eventual preview. Second, offer just “I suggest a weekly reading room.” An empty candidate gives the interface a reason to ask for a structured proposal. Third, supply a syntactically valid object with a channel entry missing its name. Extraction and parsing can both succeed. The preview flow should explain which field needs a value before the user can create anything.

A successful preview is still a read of a proposed layout. Make creation a distinct operation, using the application's existing authorization and confirmation path. Imagine the administrator loses the relevant permission after reviewing the preview. The write must check current authority before inserting a channel, and the interface should explain that a permission changed. That outcome calls for different feedback from a missing name. The extractor's behavior is visible in the skill. Strict validation, conflict handling and the permission-change scenario are checks for the larger creation workflow.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
