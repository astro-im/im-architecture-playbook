# What happens to chat latency when the keyword list changes?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![What happens to chat latency when the keyword list changes?](./assets/cover-16x9.jpg)

A moderator adds two terms to a dictionary while chats are arriving. A benchmark times one scan of 1,000 characters against 10,000 terms. That experiment tells you how long one matcher took on its input. To answer the moderator's question, also measure how long the new index takes to build and when each serving node starts using it.

## Agree on what counts as a match

Take the harmless dictionary `sea`, `sea breeze`, and `breeze bell`. The input “sea breeze bell” contains a shorter and a longer term starting at zero, plus a term starting later that overlaps the longer one. Should the engine report every span or only the longest match at each starting position? If replacements overlap, which one gets applied? Decide before comparing implementations.

The implementation called “DFA” in the design example tries each starting position, walks a nested map and remembers the last terminal node it saw. Shared prefixes can make it revisit characters. Aho–Corasick builds failure links that reuse progress when the next character does not extend the current prefix. Its reported spans depend on which terminal outputs the implementation collects. Compare offsets, lengths and final replacement text using the same contract. A single “matched” flag hides meaningful differences.

![Prefix reuse and transition costs in keyword matching](./assets/diagram-1.png)

## Time the version change under traffic

The documented design stores rule changes, invalidates caches and reloads them. One way to verify a stronger consistency property is to build a complete candidate snapshot off the request path and publish it as a unit. Each request holds one version throughout its scan. If compilation fails, keep the last usable snapshot and surface the failure to the operator.

Give the old and new dictionaries one unique harmless term each. Send the same text containing both while switching versions. Each result should correspond to exactly one complete dictionary. Record peak memory during the build, when individual nodes first serve the new version, and request P95 and P99 across that interval. Finally, run the same spans through the “replace” and “block” policies. The policy may change the user-visible result even when the matcher produces identical evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
