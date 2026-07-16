# Technical Specification

## Overview

This project turns a `SOOMFON Stream Controller SE` into a multi-app AI control surface that feels inspired by `Codex Micro` while remaining practical and app-agnostic.

The system is designed around two layers:

1. `SOOMFON device profile`
2. `Local Windows companion layer`

The device provides tactile input and per-key visuals. The companion layer provides app awareness, automation, state, and configuration.

## Product goals

- Make the SOOMFON usable as an everyday AI workflow controller.
- Use `Wispr Flow` as the primary voice input mechanism.
- Support `Claude`, `ChatGPT`, and `Codex` with a single consistent control model.
- Prefer clear, maintainable automation over brittle one-off hacks.
- Showcase strong development practice through documentation, clean commits, and reviewable pull requests.

## Supported platform

- `Windows`

Future expansion can support additional platforms, but the initial implementation is intentionally Windows-first.

## User experience goals

- One consistent 6-button layout across AI tools.
- Fast app switching with minimal cognitive load.
- Strong visual identity with custom icons and clear state colors.
- Reasonable defaults with configuration-based customization.
- Safe behavior for send/approve actions, especially when voice is involved.

## Control model

### Primary AI page

1. `Talk`
2. `New`
3. `Send`
4. `Approve`
5. `Stop`
6. `Switch`

### Talk button behavior

The `Talk` button uses `Wispr Flow`, not native in-app voice mode.

Expected flow:

1. Focus the current AI target app.
2. Place the cursor in the active prompt area.
3. Trigger the global `Wispr Flow` dictation hotkey.
4. Let the user dictate.
5. Leave submission to the `Send` button by default.

Manual send is the default behavior for `v1` because it is safer and works consistently across apps.

### Pages

- `Page 1`: Universal AI controls
- `Page 2`: Writing actions
- `Page 3`: Developer actions

## Architecture

### Layer 1: SOOMFON profile

Responsibilities:

- button mapping
- icon assignment
- page/profile switching
- execution of simple actions or local triggers

### Layer 2: Local companion layer

Responsibilities:

- detect the current target app
- focus the right window
- send the correct shortcut sequence
- manage state transitions
- expose configuration for customization
- optionally drive live key-state updates

## Technical stack

### Core tools

- `AutoHotkey`
- `PowerShell`

### Optional tools

- `Python` for a background watcher, state service, or local tray process if needed

## Repository structure

```text
assets/
  icons/
config/
  apps.json
  buttons.json
  profiles.json
docs/
  tech_spec.md
scripts/
  talk.ahk
  new.ahk
  send.ahk
  approve.ahk
  stop.ahk
  switch-target.ahk
  lib/
state/
  status.json
logs/
deploy/
  install.ps1
  validate.ps1
README.md
```

## App-driver model

Each supported AI target should be represented as a driver definition rather than hardcoded throughout scripts.

Each driver should define:

- app id
- display name
- window matching rules
- launch command
- focus routine
- new conversation action
- send action
- stop action
- approve action
- fallback behavior

### Initial drivers

- `claude`
- `chatgpt`
- `codex`

## Configuration model

The first implementation should be config-driven.

### `apps.json`

Defines supported AI targets and how to focus or automate them.

### `buttons.json`

Defines button labels, icons, actions, and state bindings.

### `profiles.json`

Defines page-level layouts such as universal AI, writing, and developer modes.

### Initial implementation note

The repository now includes starter config files for:

- app drivers
- button actions
- page profiles

Those files are intended to stabilize the shape of the system before the automation scripts are added.

## Visual system

### Buttons

- `talk`
- `new`
- `send`
- `approve`
- `stop`
- `switch`

### States

- `idle`
- `active`
- `waiting`
- `success`
- `error`
- `disabled`

### Color model

- `idle`: gray
- `active`: blue
- `waiting`: amber
- `success`: green
- `error`: red
- `listening`: orange

## Delivery plan

### Phase 0: Bootstrap

- create the repo baseline
- add README
- add technical specification
- establish structure for future slices

### Phase 1: Static profile and docs

- define button layouts
- define profiles
- define icon requirements
- document manual setup path

### Phase 2: Core automation

- add app drivers
- add action scripts
- add config loading
- make button behaviors app-aware

### Phase 3: Visual polish

- add icon pack
- add state transitions
- improve page organization

### Phase 4: Deployment and setup

- add install script
- add validation script
- add setup instructions

### Phase 5: Dynamic status

- add manual status switching
- explore automatic status detection
- integrate richer live feedback if the SOOMFON software allows it

## Deployment plan

### Local deployment responsibilities

- install SOOMFON software
- import the SOOMFON profile
- install AutoHotkey
- place scripts and config locally
- run install and validation steps

### Validation goals

- every button triggers the intended action
- `Talk` reliably starts `Wispr Flow`
- `Switch` changes the active target
- `Send`, `Stop`, and `Approve` behave safely per app
- writing and developer pages load correctly

## Risks and constraints

- The SOOMFON software may limit direct live icon or key-state updates.
- App UI changes may require driver updates.
- `Approve` semantics may differ meaningfully between `Claude` and `Codex`.
- Voice-driven auto-send is riskier than manual send and should be deferred.

## Recommended implementation strategy

Start with:

- Windows only
- one universal AI page
- `Wispr Flow` on `Talk`
- `Claude`, `ChatGPT`, and `Codex` drivers
- manual send
- static icons first
- config-first action routing

Then incrementally add:

- writing and dev pages
- deployment helpers
- richer state handling
- dynamic key status if supported

## Documentation expectations

- Keep `README.md` up to date with the project story and current status.
- Keep `docs/tech_spec.md` as the canonical architecture and delivery plan.
- Prefer short, readable docs over vague placeholders.
