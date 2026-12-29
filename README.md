# Orbit for Windows

Orbit is a native Windows assistant built in Rust. Connect a model running on your PC, then ask Orbit to compare what’s on screen, edit a project or check the result of a task across several apps.

**[Download Orbit for Windows](https://github.com/Morepips/orbit-releases/releases/latest/download/orbit-native.exe)** · [Release notes](https://github.com/Morepips/orbit-releases/releases/latest) · [All versions](https://github.com/Morepips/orbit-releases/releases)

## Start with a local model

1. Run `orbit-native.exe`. On first launch, Orbit installs for your Windows account and adds a Start menu shortcut.
2. Start a local model server with `/v1/models` and `/v1/chat/completions`. Choose a model that supports tool calls for desktop and file tasks. The server and model weights are separate downloads.
3. Open **Settings → Local AI**. Select a detected model or enter your server’s port.
4. Keep **Ask** enabled for your first task. Inspect the proposed action and its arguments before approving it.

Already installed? Go to **Settings → Updates & Version → Check for updates → Install and restart**. Orbit verifies the signed update before installation. For a manual installation, only download the executable.

## Tasks to try

| Goal | Example request |
| --- | --- |
| Compare two windows | “Compare the invoice and purchase order I have open. List missing lines and mismatched totals. Flag anything you can’t read.” |
| Read a long document | “Page through the open report. Find the renewal dates and quote the line for each one.” |
| Work across apps | “Read the schedule and draft a summary in the empty Notes window. Leave it open for review.” |
| Fix a Rust project | “Find the parser under this folder, reproduce the failing test, make a small fix and run the test again. Show me the diff.” |
| Plan under constraints | “Use these supplier quotes to find the cheapest combination covering every item. Include quantities and show the total.” |
| Check a claim | “Compare the two public announcements. Link each changed deadline to its source.” |

Orbit can read Windows accessibility controls and recognize text in screenshots. For repeated buttons, include the row label as well as the button name. For a document, open it at the starting page. Screenshots can miss small text, and some apps expose few readable controls. Double-check important figures and destinations.

## Follow a task

- **Inspect** the steps in chat to see results, timing and errors. **Activity → Tools** shows the available tools.
- **Redirect** a run by sending a correction. Orbit reads it at the next action or request boundary. Press **Esc** to stop. An action already in progress may finish.
- **Relay** a task to another open chat by naming the window and asking for a relay. Review the proposed command and anything shared with that window.
- **Game Mode** pauses chat and asks supported servers to unload the model. The server can stay running. Select **Resume AI** to continue.

## Access and privacy

**Ask** requires tool approvals. **Full access** lets tools operate with your Windows permissions without per-action review. File changes, commands and desktop input can have lasting effects. Stopping a run does not undo completed actions.

The selected model receives your messages and may receive attachments, tool results and screen content. Web tools, update checks and programs you launch can contact external services. Preferences and saved history are local plaintext files. **Incognito** excludes the current conversation from saved history. Server logs and activity records may still exist.
