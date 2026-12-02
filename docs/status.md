# Development status

[Back to the landing page](../README.md) · [Product tour](product-tour.md) · [Engineering](engineering.md)

**Showcase updated: December 2, 2026.**

BlaineDeck is under active development. Windows and Android development builds exist, and the paired USB workflow has been exercised on real hardware. The product source remains private.

## Availability

| Item | Status |
| --- | --- |
| Windows application | Private development builds |
| Android application | Private development builds |
| Public product download | Not published here |
| Public source code | Not distributed |
| Screenshots | Labeled placeholders reserved in the gallery |
| Demo video | Recording outline prepared; recording to be added |
| Pricing and purchase | Not announced |

## Established product scope

The showcase concentrates on the core implemented workflow:

- Windows host and Android client.
- Device pairing, encrypted sessions, replay checks, and host-side authorization.
- PC-authored controls and profiles, context triggers, and live system widgets.
- Streamed shell jobs and resumable coding-agent conversations.
- Project-organized conversations and phone reconnection to host-owned jobs.
- Direct USB/LAN/remote connection support, subject to transport and network setup.

An implemented mechanism does not establish that every device, network, provider version, or failure path has been tested.

## Recorded verification baseline

A full project build-and-test run was recorded on **September 1, 2026**:

| Suite | Passing cases |
| --- | ---: |
| .NET | 537 |
| Kotlin / Android unit tests | 95 |
| Tooling | 41 |
| **Distinct total** | **673** |

The Windows build completed with zero warnings and zero errors, and the Android debug APK was built. The Android release variant also passed the same 95 cases; those cases are counted only once above.

These are **historical results**, not the current test count. This showcase publication does not represent a new application build, test-suite run, independent security audit, or fresh end-to-end device/network certification.

## Release work and boundaries

- **Public distribution:** packaging, onboarding, a published download path, and release-specific verification still need a public release milestone.
- **USB setup:** the working development wired path uses an adb bridge. A packaged native Windows USB-driver experience is separate release work.
- **Remote access:** direct connections require a reachable address and suitable firewall/router configuration. Some networks need additional setup.
- **Interactive terminals:** streamed text jobs are not a pseudo-terminal; interactive terminal programs are outside the current core workflow.
- **New integrations:** browser tooling, messaging, and other expanding features are not presented here as fully verified release features.
- **Security claims:** pairing, encryption, and permissions are described as mechanisms. No external audit, certification, or absolute-security claim is made.

Public downloads, pricing, and additional verified features will be reflected here when announced. No release date is committed.

---

[Back to the landing page](../README.md)

