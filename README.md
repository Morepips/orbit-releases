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

## Build a game with Orbit

Start with what you want the player to **do**. Give Orbit an existing project folder if you have one. Mention the engine if you care which one it uses.

> I want a hillside delivery game. Let me steer a bike, take shortcuts and earn time for clean deliveries. Make the first route playable, explain the controls and check that restarting resets the clock.

> Add traffic to that route. Keep my steering settings and test what happens if I collide just as the timer expires.

For a new 2D Windows project, Orbit can write original Rust gameplay into a dependency-free project. The project includes a fixed 60 Hz simulation, keyboard input, drawing functions, restart, a design file and a 600-step rendering check. Building and testing require the Rust toolchain. Ask Orbit to explain the tests and show how to change one mechanic. The rendering check can catch a blank frame sequence or a crash. It cannot judge whether a game feels good.

For existing projects, Orbit can inspect the folder, edit source and help diagnose problems. Try “Show me how to turn these three market stalls into reusable pieces. Explain the pivot, collision shape and which colors to expose.” In Unity that might be a prefab with variants, in Unreal a Blueprint Actor, and in Godot a reusable scene.

Project review flags potential problems with file and line references, including empty Unity script references, missing Godot resource paths and repeated scene searches inside frame callbacks. These are leads to investigate. Native editor builds, binary asset changes, playtesting and performance measurements depend on the tools installed on your PC. Ask for measured frame times on the same scene before and after a change.

### Make a 3D prototype

> I’m new to Unity. Make a 3D mountain courier route with two deliveries, a checkpoint and a patrolling guard. Give me 45 seconds and add five more for each delivery. Test the route and show me how to replace the checkpoint with a beacon.

Name **Unity 6** or **Unreal Engine 5** and give Orbit a new folder or a trusted project root. Orbit can add a separate stage with an editable map, Rust gameplay and the engine code to display it. It checks walking routes, tests movement and objectives, and builds a Windows x64 library. Building runs project code and requires Rust with the MSVC toolchain and Windows SDK. Close the editor before rebuilding.

- **Unity** — Open the project and choose **Orbit → New playable scene**. Select Orbit Stage and assign a centered beacon prefab to Visuals element 4. Press Play.
- **Unreal** — Build the OrbitStage C++ plugin with the Unreal toolchain. Place an Orbit Stage Actor at the origin in a new lit level. Use a GameMode without a default pawn. Set Visuals element 4 to a beacon mesh on the actor or a Blueprint child. Press Play.

Move with WASD, sprint with Shift, jump with Space and restart with R. Collect all the tokens and reach the exit. Open `OrbitGameplay/GAME.md` for the design and visual slots. Ask Orbit to change one rule at a time and add a test for it. Check the camera, materials, controls and frame times in your editor. The Rust tests cover gameplay and frame data only.

## Follow a task

- **Inspect** the steps in chat to see results, timing and errors. **Activity → Tools** shows the available tools.
- **Redirect** a run by sending a correction. Orbit reads it at the next action or request boundary. Press **Esc** to stop. An action already in progress may finish.
- **Relay** a task to another open chat by naming the window and asking for a relay. Review the proposed command and anything shared with that window.
- **Game Mode** pauses chat and asks supported servers to unload the model. The server can stay running. Select **Resume AI** to continue.

## Access and privacy

**Ask** requires tool approvals. **Full access** lets tools operate with your Windows permissions without per-action review. File changes, commands and desktop input can have lasting effects. Stopping a run does not undo completed actions.

The selected model receives your messages and may receive attachments, tool results and screen content. Web tools, update checks and programs you launch can contact external services. Preferences and saved history are local plaintext files. **Incognito** excludes the current conversation from saved history. Server logs and activity records may still exist.
