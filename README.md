<p align="center">
  <img src="media/banner.svg" alt="BlaineDeck — a development control surface for Windows and Android" width="100%">
</p>

<p align="center">
  <strong>Run development tasks on your PC. Follow and steer them from your phone.</strong><br>
  An independent Windows + Android product by <a href="https://github.com/Peter-Greek">Panagiotis Hairatidis</a>.
</p>

<p align="center">
  <a href="docs/product-tour.md">Product tour</a> ·
  <a href="docs/demo.md">Demo video</a> ·
  <a href="docs/engineering.md">Engineering</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/status.md">Development status</a>
</p>

---

BlaineDeck connects a paired Android phone to a Windows development environment. Start or resume coding-agent conversations, follow streamed output, run configured commands, and use a customizable control deck without staying at your desk.

The PC owns the jobs, profiles, permissions, and secrets. The phone provides another way to interact with that same workflow over USB or a direct network connection.

**Status:** actively developed, with private Windows and Android builds. Public downloads and pricing have not been announced. This repository is the public product and engineering showcase; the application source remains private.

## At a glance

| | |
| --- | --- |
| **Product** | Desktop development workspace with a paired mobile companion |
| **Platforms** | Windows host and Android client |
| **Stack** | C#, .NET 10, WinUI 3, Kotlin, Jetpack Compose |
| **Core work** | Agent orchestration, streamed jobs, cross-platform protocols, authorization, and device integration |
| **Ownership** | Independent project: product direction, architecture, implementation, testing, and release tooling |
| **Development** | Began August 2026; ongoing |

## What you can do

- **Continue development conversations from your phone.** Run and resume Claude Code, Codex, and local Ollama sessions on the PC, with streamed responses and follow-up input.
- **Keep track of work across devices.** Browse project-organized chats and reconnect to running jobs without starting a new conversation.
- **Build a control deck for your workflow.** Configure buttons, launchers, streamed commands, status widgets, and profiles that respond to desktop context.
- **Keep execution under the PC's control.** Device pairing, encrypted sessions, and host-enforced capabilities govern what a connected device can do.

The core phone-to-PC workflow needs no BlaineDeck account or hosted relay. Hosted AI tools still communicate with their providers; local Ollama sessions run against a local model.

## See the product

### Demo video

[![Demo video placeholder — a recorded walkthrough will be added here](media/demo/demo-placeholder.svg)](docs/demo.md)

**Video recording to be added.** The [demo outline](docs/demo.md) follows one task from the desktop to the phone and back.

### Screenshots

<table>
  <tr>
    <td width="50%">
      <a href="docs/product-tour.md#desktop-workspace"><img src="media/screenshots/desktop-workspace.svg" alt="Screenshot placeholder: Windows development workspace" width="100%"></a>
      <strong>Windows workspace</strong><br>
      Projects, conversations, and streamed development work.
    </td>
    <td width="50%">
      <a href="docs/product-tour.md#phone-console"><img src="media/screenshots/phone-console.svg" alt="Screenshot placeholder: Android conversation and job console" width="100%"></a>
      <strong>Android companion</strong><br>
      Follow output and continue the same conversation.
    </td>
  </tr>
</table>

*These are labeled media placeholders, not application screenshots. The [product tour](docs/product-tour.md) reserves additional slots for the deck editor and connection settings.*

## Engineering behind the experience

The difficult work is keeping a two-device workflow coherent when processes produce large output, a connection drops, or a device's permissions change.

| Engineering problem | Approach | Read more |
| --- | --- | --- |
| Long-running commands can stall on full output pipes | Drain stdout and stderr concurrently; exercise the failure with real-process regression tests | [Process management](docs/engineering.md#process-management-with-real-failure-cases) |
| A reconnecting phone needs the correct continuation | Host-owned jobs, numbered output, and replay from the client's cursor | [Reconnect and resume](docs/engineering.md#reconnect-without-restarting-the-work) |
| Transport changes must not leave stale permissions | Derive session capabilities from current authentication and connection facts | [Authorization](docs/engineering.md#authorization-that-follows-the-session) |
| C# and Kotlin must agree on every wire message | Explicit message contracts and shared cryptographic conformance vectors | [Cross-platform compatibility](docs/engineering.md#two-platforms-one-contract) |

For a technical walkthrough, start with [engineering decisions](docs/engineering.md), then the [architecture overview](docs/architecture.md). The [status page](docs/status.md) separates the established core, historical verification, and ongoing release work.

## About the developer

I'm **Panagiotis Hairatidis**, a software engineer and technical founder. BlaineDeck brings together my interests in developer tools, systems integration, local-first applications, and usable security boundaries.

I'm interested in software-engineering opportunities involving developer tools, desktop/mobile applications, backend systems, and product ownership.

[GitHub](https://github.com/Peter-Greek) · [LinkedIn](https://www.linkedin.com/in/phairatidis/) · [Email](mailto:phairatidis@gmail.com)

---

**Repository scope:** product information, engineering write-ups, and media. BlaineDeck application source and private development data are not distributed here. See [repository notice](NOTICE.md).

