# Which native SDK did the app load if both builds have the same version?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Which native SDK did the app load if both builds have the same version?](./assets/cover-16x9.jpg)

A maintainer rebuilds a native chat SDK. The app team reinstalls its client and reads the expected version string. Yesterday's build returned that very same string. If the two builds share a version, an old binary can pass this check just as easily as the new one. To answer which bytes reached the phone, follow the library through dependency resolution, packaging and loading.

**TL;DR** Match the ABI and stripping stage before comparing bytes. Then exercise the changed entry point using the package you actually installed.

## Establish the identity of the input

Keep the source revision, build manifest, platform, ABI and content digest together for each delivered artifact. In one same-version protocol artifact check, the team fetched the dependency into an empty cache, inspected the newly added types and compared five C++ architecture artifacts byte for byte. The manifest identified the source revision. This established which files the clean dependency fetch had supplied. The application packager could still select another copy later.

## Compare like with like inside the package

Android packaging may strip debug symbols. The distributed unstripped library and a correctly packaged copy can therefore have different digests. Extract the target library from its ABI directory in the final application package. Compare it to the output from the same architecture at the same stripping stage. The snapshot delivery record included this comparison for two Android architectures.

![Tracing a same-version rebuild into the application package](./assets/diagram-1.png)

If the comparison fails, trace the selected input and processing stage before blaming the cache. Also inspect the export table for the feature the app needs. For a native conversation snapshot, that means finding both the query and its companion page-release entry point. A binding that resolves the query but cannot release its result has only half of the required interface.

## Let the installed host exercise the change

Install the exact package that was inspected. Read the runtime version as a sanity check and call the changed operation through the host binding. For the snapshot feature, use a known local conversation, check its returned name and release the page. Record the device and observed result.

In the handoff, record whether the package contains the expected library, whether the target device loaded it and whether the changed scenario behaved as intended. Byte equality can establish the first claim without a phone. Export inspection can locate an entry point without ever calling it. The remaining evidence comes from the installed host.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
