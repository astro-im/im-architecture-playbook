# Where should a persona reminder go in a five-message conversation?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Where should a persona reminder go in a five-message conversation?](./assets-en/cover-16x9.jpg)

“What about the second one?” fits comfortably inside any context window. Understanding it may require both halves of the preceding exchange. If a user asked about two release plans and the assistant named them in order, keeping the answer without its question loses the comparison. Removing the answer leaves “the second one” without a referent. A prompt can meet its length budget and still fail this basic reading test.

## Lay out the turns before inserting an instruction

Use two historical exchanges. In the first, the user asks what has to ship and the assistant lists the requirements. In the second, the user asks for two rollout options and the assistant describes them. The fifth message is the current user's follow-up about the second option. Write down the role and the purpose of each message. You now have two complete historical question-and-answer pairs and a final question still awaiting an answer.

AstroIM's prompt assembly test places a persona reminder before the penultimate turn. In this example the reminder belongs before the second historical question. Counting back two individual messages would put it inside that exchange. Inspect the tail of the assembled sequence. Its final three roles should be the historical user, the historical assistant and the current user, in order. Appending the reminder after the current question would give the model a different final speaker.

![Prompt assembly around complete question-and-answer turns](./assets-en/diagram-1.png)

## Test vocabulary separately from position

Give the conversation one term from the configured glossary and leave a second glossary term unused. The dynamic injection should include the matching entry and omit its unrelated neighbor. Assert both outcomes. A test that only checks for the required definition can pass while shipping the entire glossary on every request.

The role sequence and the glossary entries are deterministic assembly outputs. Inspect them directly without generating a response. Add a case containing only the current input to check that the final role is still the user when no history is available.

A token budget brings another question. Suppose a long historical answer pushes this same conversation past the limit. Which entire turn can the builder drop while leaving a coherent follow-up? Give that boundary its own test and inspect the retained turns. The five-message example establishes the reminder's position for that fixture. It provides no measurement of how much history fits or whether the model will answer the comparison correctly.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)
