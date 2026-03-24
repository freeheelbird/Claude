# Agent and skill scaffold

This folder turns the research notes into a more formal, reusable structure.

## Structure

- `shared/` — common routing and source-priority rules
- `codex/` — Codex-oriented AGENTS and skill files
- `github-copilot/` — Copilot project instructions and reusable prompt files
- `claude/` — Claude project knowledge and skill-style files

## Design principles

- Prefer official Stereolabs docs, support articles, and repos.
- Distinguish current setup docs from historical sample repos.
- Route by user intent: Windows, Unity, AI, robotics, or VR passthrough.
- Keep skills narrow and composable.
- Treat compatibility claims cautiously when a source looks historically scoped.

## Recommended ingestion order

1. `shared/00_agent-ingestion-guide.md`
2. `shared/01_domain-routing.md`
3. `shared/02_source-priority.md`
4. platform-specific files under `codex/`, `github-copilot/`, or `claude/`
