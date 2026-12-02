# Architecture

[Back to the landing page](../README.md) · [Engineering decisions](engineering.md) · [Development status](status.md)

BlaineDeck has a Windows host and an Android client. The PC owns execution and durable application state. The phone presents the control surface and sends requests through an authenticated session.

This diagram describes the core phone-to-PC workflow.

```mermaid
flowchart LR
    subgraph Phone["Android companion · Kotlin / Compose"]
        UI["Chats and control deck"]
        Client["Authenticated client"]
        UI <--> Client
    end

    subgraph PC["Windows host · C# / .NET / WinUI 3"]
        Session["Session and capability checks"]
        Jobs["Agent and shell jobs"]
        Profiles["Profiles and context"]
        Storage["Local journals and protected stores"]
        Session <--> Jobs
        Session <--> Profiles
        Jobs <--> Storage
        Profiles <--> Storage
    end

    Client <-->|"USB or direct TCP · encrypted records"| Session
    Jobs <--> CLIs["Installed coding-agent CLIs"]
    CLIs -.-> Hosted["Hosted model providers"]
    CLIs -.-> Local["Local Ollama models"]
```

## Responsibilities

| Layer | Responsibility |
| --- | --- |
| Windows domain | Profiles, action definitions, context rules, and authorization policy |
| Windows host | Session composition, pairing, action dispatch, agent and shell jobs |
| Protocol | Framing, message types, job events, and matching C#/Kotlin representations |
| Security | Device identity, authenticated key exchange, encrypted records, and replay rejection |
| Transports | USB and TCP connections; discovery and address handling |
| Windows UI | Project and chat workspace, deck configuration, and host settings |
| Android UI | Connection management, mobile conversations, deck rendering, and local device state |
| Storage | PC-owned profiles and transcripts; protected keys and secrets on their respective devices |

Domain rules are kept separate from platform, transport, storage, and cryptographic implementations. An action arriving through a connection still passes through the host's authorization policy.

## Job and conversation lifecycle

1. A configured action or chat starts a job on the PC.
2. The host launches the selected CLI or command and reads output while the process runs.
3. Output is assigned sequence numbers and forwarded to connected clients.
4. If the phone disconnects, the job remains on the host.
5. On reconnection, the client requests available output after its last cursor.
6. Agent conversations use the underlying CLI's session/resume mechanism for follow-up turns; transcripts are journaled on the PC.

The phone connection and the running job have different lifetimes. Host restarts are handled through persisted conversation state rather than by assuming a child process can safely continue unmanaged.

## Identity and authorization

- The PC and phone have separate device identities.
- Pairing establishes trusted peers; subsequent sessions authenticate those identities.
- The session layer uses ephemeral key agreement, AES-256-GCM records, counters, and replay checks.
- Windows protects stored secrets using DPAPI; Android stores device keys through Android Keystore.
- The PC resolves configured actions and secret references locally.
- Session capabilities are derived from authentication and connection facts. Pairing does not grant unrestricted command execution.
- Actions marked sensitive retain stricter connection requirements.

These describe implementation mechanisms, not an independent security audit or a guarantee of absolute security.

## Network and provider boundaries

The core connection is between the paired phone and PC. No BlaineDeck account or hosted relay is required for that workflow. Direct remote connections depend on network reachability and firewall/router configuration; this is not universal remote access.

A hosted coding agent still communicates with its own provider from the PC. A local Ollama configuration uses a locally running model. Keeping BlaineDeck's host local does not make every integrated AI service local.

---

[Back to the landing page](../README.md)

