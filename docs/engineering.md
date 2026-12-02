# Engineering decisions

[Back to the landing page](../README.md) · [Architecture](architecture.md) · [Verification and status](status.md)

BlaineDeck is an independent product spanning two native applications and a shared protocol. I own the product direction, architecture, integration, testing approach, and release workflow.

The examples below explain concrete engineering problems and the decisions behind the current implementation. They are technical summaries; the proprietary application source is not distributed here.

## Process management with real failure cases

**Problem.** A subprocess can block when its output pipe fills. If its parent waits for exit before reading stdout or stderr, neither side can make progress. A command that looks reliable on a short response can hang on a real build log.

**Approach.** Read stdout and stderr concurrently while the process runs. Handle cancellation and exit status independently of output consumption. Bind agent processes to the host's Windows job lifetime where supported so a host failure does not silently leave an unmanaged agent running beside a resumed replacement.

**Validation.** Regression tests launch real child processes that emit more than a pipe buffer and processes that write heavily to stderr. They check that execution returns within a bounded timeout. This failure requires exercising actual process I/O rather than substituting an in-memory fake.

**Tradeoff.** Text-streamed jobs are simpler to forward and replay, but they are not a full interactive terminal. Programs requiring a TTY need a different execution path.

## Reconnect without restarting the work

**Problem.** A phone connection is intermittent; a development task may run for minutes. Tying the task to one socket would turn a brief interruption into lost work or a duplicate invocation.

**Approach.** Keep jobs on the host, assign output monotonically increasing sequence numbers, and let a reconnecting client resume from its cursor. Serialize output numbering and broadcast so concurrent stdout/stderr writers cannot publish chunks in an order the client would discard.

Persist conversation history and continuation information separately from the active connection. Preserve the job's sequence position when restoring a conversation after a host restart.

**Tradeoff.** Transcript retention is bounded. Reconnection restores available recorded output; it is not a promise of unlimited history or seamless survival of every possible host failure.

## Authorization that follows the session

**Problem.** A permission granted over one connection must not accidentally remain active after its supporting facts change. Duplicating checks across handlers makes that behavior hard to reason about.

**Approach.** Derive session state from authentication and connection facts, then resolve capabilities through one host-side policy. Request handlers demand the relevant capability. The phone invokes a configured control by identifier; the PC resolves the underlying action and any secret references.

**Tradeoff.** New actions need an explicit permission decision. Authentication, connection admission, and authorization answer different questions and are kept separate.

## Two platforms, one contract

**Problem.** A C# host and Kotlin client must agree on framing, message discriminators, cryptographic inputs, and output sequence behavior. A locally passing test suite can miss a peer incompatibility.

**Approach.** Maintain explicit protocol models on both platforms and cross-language conformance vectors for cryptographic behavior. Treat incompatible wire-format changes as protocol-version changes. Verify relevant protocol and security changes on both platforms.

**Tradeoff.** Maintaining two representations requires discipline and coordinated tests. It avoids forcing platform UI code into a shared abstraction that does not fit either environment.

## One owner for configuration

**Problem.** If the phone and PC independently resolve profile inheritance, permissions, and secrets, their answers can diverge.

**Approach.** Keep profiles and action definitions authoritative on the PC. Resolve inherited profiles there and send the client the result it needs to render. Keep secret resolution on the host and leave the mobile UI focused on presentation and requests.

**Tradeoff.** The host must be reachable for live actions. The phone is a companion to the development machine rather than an independent execution environment.

## Development and verification

Development uses AI-assisted implementation and review alongside regression tests and real-device checks. The engineering responsibility includes identifying incorrect behavior, choosing meaningful tests, and validating the integrated Windows/Android workflow.

The recorded verification baseline and its date are listed in [development status](status.md). Historical test results are not presented as a current CI badge.

---

[Back to the landing page](../README.md)

