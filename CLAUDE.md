# AI Anime Studio — Claude Code Project Instructions

## Project purpose
AI Anime Studio is a Windows-first, resource-conscious anime production and learning pipeline. It coordinates assets, character identity, datasets, training, image/video generation, shots, and editing handoff. It is not intended to be only a prompt-to-video wrapper.

## Read before substantial work
- `docs/shared-knowledge/ANIMESTUDIO_MASTER.md` — consolidated project overview, PC environment, status snapshot, design decisions, history, TODO, handover, and sync workflow.
- The other files under `docs/shared-knowledge/` are the original detailed notes and may be consulted when needed.

Source code and current tests are authoritative for implementation. Shared documents summarize intent and status; verify them against code before changing behavior.

## Hard constraints
- Primary local target: Windows + NVIDIA GeForce RTX 3050 with 6 GB VRAM.
- Prefer SD 1.5-class, low-VRAM, batch-size-1, short-preview workflows unless measured evidence supports another configuration.
- Do not assume a model fits in 6 GB VRAM because it can be downloaded or launched elsewhere. Estimate VRAM/RAM/disk needs and offer a safe fallback.
- Do not start GPU-heavy generation or training during inspection, tests, or setup without the user's explicit approval.
- LoRA training must remain gated by readiness checks and an explicit execution action. Never bypass `--execute`, source-rights checks, reviewed-dataset requirements, or readiness gates.
- Do not silently overwrite user assets, approved character sheets, manifests, timelines, or training outputs. Preserve revision/history where supported.
- Keep human review in the loop for character identity, clean-frame selection, rig approval, and training-source rights.
- Treat ComfyUI, Kohya_ss/sd-scripts, FFmpeg, WD14, and Unity as integrations; keep manifests and paths explicit.
- Do not claim a feature is implemented based only on a roadmap, old conversation, or documentation. Verify code and tests.
- Do not merge open pull requests or rewrite Git history unless the user explicitly asks.

## Working style
- The user is a beginner programmer and prefers clear, step-by-step Japanese instructions, including exact Windows/PowerShell commands and paths.
- Explain what a command does before asking the user to run it. Prefer small, reversible changes.
- Inspect repository, current branch, working tree, relevant implementation, and tests before editing.
- Make the smallest change that solves the task. Add/update tests for behavior changes.
- Run focused, non-GPU tests first. State exactly which tests were run and which were not.
- Never claim a test, GPU run, or local Windows verification succeeded unless it was actually executed in that environment.
- Keep docs current when implementation or design decisions materially change.

## Architecture
A shared manifest/profile-driven Python core manages assets and character data, while optional providers and export adapters connect training, ComfyUI generation, video analysis, shot/timeline workflows, and Unity/editing tools.

## Development workflow
1. Inspect relevant files and git status.
2. Confirm whether the requested change is documentation-only, CPU-only, or GPU/model dependent.
3. Propose a small plan and identify risks.
4. Implement on a feature branch; do not commit to `main` unless requested.
5. Run focused tests and report evidence.
6. Update `docs/shared-knowledge/CURRENT_STATUS.md` and `TODO.md` when status changes.
7. Summarize changed files, commands, results, remaining risks, and next action in Japanese.

## Git coordination
- Shared project instructions belong in this tracked `CLAUDE.md`.
- Keep machine-specific paths, secrets, tokens, credentials, and private local settings out of tracked files.
- Before pushing, inspect `git diff` and `git status`.
- Use pull requests for reviewable feature changes. Never merge PR #1 or PR #2 automatically.
