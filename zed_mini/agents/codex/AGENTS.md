# AGENTS.md — ZED Mini workspace guidance for Codex

## Purpose

This workspace contains research and reusable skills for Stereolabs ZED Mini questions.

## Routing

Route user requests to the nearest domain:
- Windows setup → `docs/02_windows-only.md`
- Unity → `docs/03_unity.md`
- AI capabilities → `docs/04_ai-capabilities.md`
- Robotics → `docs/05_robotics.md`
- Oculus / VR passthrough → `docs/10_oculus-and-vr.md`

## Source discipline

- Prefer official docs and support pages over repo README claims when they conflict.
- Treat `zed-oculus` as a legacy sample unless the user explicitly wants low-level Oculus sample detail.
- When a source mentions older SDK versions, do not assume that version is the current best target.

## Output style

- Give practical next steps.
- Separate present-day recommendations from historical notes.
- Make platform constraints explicit: Windows vs Linux, Unity vs ROS 2, PC-tethered vs standalone VR.
