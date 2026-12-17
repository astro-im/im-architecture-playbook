# The same native SDK works on a phone and fails in an emulator

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The same native SDK works on a phone and fails in an emulator](./assets/cover-16x9.jpg)

A Flutter app loads its chat SDK on an Android phone. The same Dart binding opens on an emulator and reports a missing library. In a different build the library loads, then symbol lookup fails for a newly added function. Both failures can appear at startup. One question concerns which binary the loader can open. The other concerns what that binary actually exports.

**TL;DR** Start from the failing app package. Identify its platform slice, runtime dependencies and public exports before changing the binding.

## Inspect the delivery unit for each target

| Target | Artifact to examine | Detail that affects loading |
| --- | --- | --- |
| Android | Native libraries in each ABI directory | Ship the matching SDK and its required C++ runtime for each supported ABI. |
| iOS | XCFramework | Check the target platform for each slice, including device and simulator. |
| macOS | Dynamic library | Inspect its linked dependencies on a machine without the build toolchain. |

An arm64 phone build tells you little about an x86_64 emulator package. On Apple platforms two slices can both contain arm64 instructions while targeting different platform environments. Open the app package for the failing target and inspect its selected library and dependencies before editing a language binding.

![Native delivery packages and their host bindings](./assets/diagram-1.png)

## Treat the public C header as a contract

Pick one operation the binding calls early, such as setting the storage directory. Check the declaration in the public header, the name and parameter types expected by the binding, and the definition actually exported from the linked library. A header from a newer package can compile while the loader resolves symbols against an older binary.

The build design keeps third-party implementation details private and selects domain modules as build targets. This limits accidental exposure of dependency symbols. It also makes the module list part of the delivery agreement. For a reduced build, check that the selected feature and its required entry points survived linking.

## Install what you inspected

Build the host again, install the package and use a minimal caller to read the runtime version and invoke the changed operation. On macOS, repeat the load in a clean environment to catch dependencies resolved from a developer's local toolchain. Save the source revision, target ABI, selected library and observed call result with the report. A hot reload is useful for Dart UI changes. Replacing the native library requires following it through packaging and loading on the target where it failed.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)
