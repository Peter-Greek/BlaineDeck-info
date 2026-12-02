# Product tour

[Back to the landing page](../README.md) · [Demo video](demo.md) · [Engineering](engineering.md)

BlaineDeck gives a Windows development workspace a paired Android companion. A typical workflow starts at the PC, continues on the phone, and returns to the same host-owned conversation.

The image slots below will be replaced with actual application captures. They are placeholders rather than UI mockups.

## Desktop workspace

![Screenshot placeholder: Windows workspace](../media/screenshots/desktop-workspace.svg)

**The experience:** projects and conversations live together in the Windows workspace. Start a coding-agent chat, inspect its output, and return to saved conversations.

**Suggested capture:** a project sidebar, an open conversation, and a short development task using a sample repository.

## Phone console

![Screenshot placeholder: Android console](../media/screenshots/phone-console.svg)

**The experience:** the Android client follows the same PC-hosted conversation, streams output, and sends follow-up input. Reconnecting attaches to the existing job and replays available output from the last received position.

**Suggested capture:** the same conversation as the desktop image, with a short answer, a follow-up input box, and connection state visible. Usage information is shown when the selected agent supplies it.

## Customizable control deck

![Screenshot placeholder: deck editor and controls](../media/screenshots/deck-editor.svg)

**The experience:** configure launchers, command buttons, status widgets, and context-sensitive profiles on the PC. The phone receives the resolved profile rather than maintaining a second profile-editing system.

**Suggested capture:** a small developer deck with an application launcher, a streamed build command, and CPU/memory widgets.

## Pairing and connection settings

![Screenshot placeholder: pairing and connection settings](../media/screenshots/connection-settings.svg)

**The experience:** pair a phone with the host, then use the established identity over supported connections. The PC remains responsible for permissions and action definitions.

**Suggested capture:** a redacted paired-device view or connection settings screen. Do not expose a live pairing code or personal network information.

## A normal session

1. Choose a project and a configured agent on Windows.
2. Start a task and watch the first output.
3. Open the same conversation on the paired phone.
4. Send a follow-up or use a configured deck action.
5. Reconnect after a connection interruption and continue from the available transcript.

See [development status](status.md) for current boundaries, including public distribution and interactive-terminal support.

---

[Back to the landing page](../README.md)

