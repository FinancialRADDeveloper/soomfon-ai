# soomfon-ai

`soomfon-ai` is a Windows-first companion project for turning a SOOMFON 6-key stream controller into a polished AI control surface for `ChatGPT`, `Codex`, and `Claude`, with `Wispr Flow` as the voice entrypoint.

The goal is to build something that is useful day to day and also demonstrates strong engineering practice:

- clear architecture
- understandable automation
- configuration over hardcoding
- intentional commits
- small, reviewable pull requests

## Project goals

- Provide a universal 6-button control layout for AI workflows.
- Support `Wispr Flow` for dictation on the primary talk button.
- Support `ChatGPT`, `Codex`, and `Claude` through app-aware drivers.
- Keep the SOOMFON profile simple while a local companion layer handles orchestration.
- Ship with documentation, deployment steps, and a clean repo structure from the start.

## Planned feature slices

1. Repository bootstrap and technical specification
2. Core config model and folder structure
3. Windows automation scripts for app targeting and actions
4. Icon pack and visual state system
5. Deployment helpers and setup docs
6. Dynamic status and profile switching improvements

## Working approach

- Default branch stays stable.
- New work lands in focused feature branches.
- Each feature branch should produce a human-readable draft PR.
- README and technical documentation should stay current as the project evolves.

## Initial repository structure

```text
docs/
assets/
config/
scripts/
state/
logs/
deploy/
```

## Configuration model

The first implementation is intentionally configuration-first.

- [config/apps.json](C:\Code\soomfon-ai\config\apps.json) defines target app drivers and focus behavior.
- [config/buttons.json](C:\Code\soomfon-ai\config\buttons.json) defines the 6-button actions and state bindings.
- [config/profiles.json](C:\Code\soomfon-ai\config\profiles.json) defines the page layouts for universal AI, writing, and developer workflows.

This keeps the automation layer understandable and gives future PRs a stable contract to build on.

## Status

- `main`
  Bootstrap repository structure complete.
- `agent/add-core-config-model`
  Initial app, button, and profile configuration in progress.
