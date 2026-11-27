# Design summary

The [full design document](https://github.com/EltyCodeSpace/BrowserLT/blob/main/docs/superpowers/specs/2026-11-27-browserlt-design.md) is the source of truth. This page is the short version.

## What it is

Arc shuts down on 22 December 2026. BrowserLT keeps Arc's workflow and adds two rules: use as little RAM as a Chromium browser can, and send no data to third parties.

## How it is built

BrowserLT is a **fork of Chromium kept as a patch set**. The repository holds patches, new source files and build scripts; Chromium's source is downloaded at a pinned version and the patches are applied. The first patch layer is planned to be ungoogled-chromium, which already removes most Google traffic.

Everything the project adds is written in C++, the language of Chromium.

## Approaches considered

| Approach | Outcome |
|---|---|
| Separate shell around embedded Chromium (CEF) | Rejected: only part of the extension API, and every browser basic would be built by hand |
| **Fork Chromium** | **Chosen**: full extension support, all browser basics exist, native interface |
| System webview | Rejected: not Chromium on macOS and Linux |
| Servo | Rejected: not Chromium, web compatibility incomplete |

## Main risks

- **Upstream updates.** Chromium releases roughly every four weeks. Falling behind means shipping known security holes. Patches are kept shallow to make updates cheap.
- **Build cost.** Each target needs about 100 GB of disk, 32 GB of RAM and several hours.
- **Spaces with separate logins.** Chromium ties a window to one profile. Phase 0 tests whether each Space can have its own cookie storage.

## Targets

macOS (Intel and Apple Silicon), Windows (x64 and ARM64), Linux (Ubuntu and Debian first, as a .deb package).

## Licence

MPL-2.0 for the project's own code. Chromium and other third-party code keep their own licences.
