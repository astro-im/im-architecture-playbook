# What should “clear my memory” remove from a shared lunch plan?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![What should “clear my memory” remove from a shared lunch plan?](./assets/cover-16x9.jpg)

Lin tells an assistant that he avoids spicy food. Zheng suggests booking lunch for Friday. The assistant stores a personal note about Lin and includes both contributions in a shared summary. Later, Lin asks it to clear his memory. Deleting only his personal note leaves another route for the preference to surface. Removing the entire shared summary also erases Zheng's plan.

## A shared card has one scope and several speakers

AstroIM's rolling memory manager distinguishes the owner of a card from the author of a line. A personal card can be selected by application and user. A group or channel owns its shared summary, so a user ID on the card as a whole would be the wrong unit for a selective removal. When the author of a contribution is known, the summary can retain a speaker marker with the line.

The implementation of `clearByUser` starts two asynchronous operations. One soft-deletes the user's personal cards in the current application. The other examines active shared cards in the relevant group and channel scopes and removes lines attributed to that user. If a card changed and text remains, the manager saves the remainder under its existing scope. If nothing remains, it soft-deletes the card. Completion waits for both operations.

![Personal cards and speaker-attributed lines in shared memory](./assets/diagram-1.png)

## Read the surviving cards through recall

Build three cards for the lunch example. The first belongs to Lin. The second has one attributed line from each speaker and an older line without a speaker marker. The third is shared but contains only Lin's attributed text. After cleanup, inspect what the assistant can recall. The personal and third cards should drop out. Zheng's line and the unattributed line should survive on the mixed card. Repeat the request and check that those survivors stay intact.

This behavior sets a precise limit on the promise made by the button. It can remove attributed contributions while preserving another person's words. If Zheng later paraphrases Lin's preference, that paraphrase belongs to Zheng's line. A legacy entry without attribution also remains. Looking for the display name in the text would both miss renamed users and endanger unrelated people with the same name.

Original messages, exports and backups have separate lifecycles. A further test for the memory store itself would interleave a cleanup with a writer holding an older copy of the shared summary. A successful sequential recall check leaves that concurrent update case open.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
