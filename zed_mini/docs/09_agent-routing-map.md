# Agent routing map for ZED Mini research

Generated: 2026-03-23

## Purpose

This file is a compact retrieval map for turning the research pack into:
- Codex skills
- GitHub Copilot custom instructions / project notes
- Claude project knowledge
- local implementation prompts

Instead of making a future assistant read everything, route the request by intent.

## Route by intent

### Intent: Windows setup or validation

Use first:
- `02_windows-only.md`

Then inspect:
- official Windows SDK install docs
- tools docs
- samples page

Typical user asks:
- Can I use ZED Mini with only a Windows PC?
- How do I validate the camera before writing code?
- Which sample should I run first?

Expected outputs:
- installation checklist
- validation checklist
- first sample recommendation
- fallback troubleshooting sequence

## Intent: Unity development

Use first:
- `03_unity.md`

Then inspect:
- Unity docs
- `zed-unity`
- samples page Unity section

Typical user asks:
- How do I install the Unity package?
- How do I make a first passthrough / MR scene?
- Which sample scene is the right starting point?

Expected outputs:
- package install steps
- scene recommendation
- version caveats
- first test plan

## Intent: AI or computer vision capability planning

Use first:
- `04_ai-capabilities.md`

Then inspect:
- `zed-sdk`
- `zed-python-api`
- official AI module docs
- samples page relevant sections

Typical user asks:
- Can ZED Mini do object detection?
- Can it estimate bodies / skeletons?
- Should I use Python or C++ for my detector?

Expected outputs:
- capability map
- built-in vs custom model decision
- language/runtime recommendation
- first prototype path

## Intent: robotics and robot integration

Use first:
- `05_robotics.md`

Then inspect:
- `zed-ros2-wrapper`
- `zed-ros2-examples`
- official ROS 2 docs

Typical user asks:
- How do I use ZED Mini on a robot?
- Can it publish depth and point clouds in ROS 2?
- How do I start multi-camera or localization work?

Expected outputs:
- Linux / ROS 2 recommendation
- package install steps
- launch command starting point
- next example to run

## Intent: low-level capture or custom acquisition

Use first:
- `08_open-source-ecosystem.md`

Then inspect:
- `zed-open-capture`
- open-capture API docs

Typical user asks:
- Can I get raw frames without the full SDK stack?
- Can I build my own acquisition pipeline?
- Does this path avoid CUDA?

Expected outputs:
- fit / no-fit answer
- Linux constraint warning
- build prerequisites
- repo + example recommendation

## Intent: which repo should I start from?

Use first:
- `08_open-source-ecosystem.md`

Then inspect:
- the specific repo identified by platform and goal

Typical user asks:
- Which Stereolabs repo matters for my project?
- Where are the working examples?
- What is the difference between zed-sdk and zed-open-capture?

Expected outputs:
- repo shortlist
- why each repo matters
- exact docs pages to pair with each repo

## Retrieval priorities

### Highest priority sources

1. Official Stereolabs docs
2. Official Stereolabs GitHub organization and repos
3. Official sample and tutorial pages

### Lower priority sources

4. Community repos found through GitHub topics
5. Older ROS wiki pointers

## Guardrails for future agents

- Do not assume Linux robotics instructions apply cleanly to Windows-only work.
- Do not send Unity-first users into ROS 2 unless they actually need robotics.
- Do not send Windows-first users into Open Capture unless they explicitly need low-level capture and are willing to use Linux.
- Do not assume the community GitHub topic pages are as authoritative as the official Stereolabs repos.
- Prefer sample-driven onboarding before custom architecture advice.

## Suggested skill inventory update

Add these to the existing skill pack outline:
- `zed_repo_router`
- `zed_open_capture_fit_checker`
- `zed_ros2_example_selector`

## Example system block for a repo router skill

```md
---
name: zed_repo_router
purpose: Route a ZED Mini question to the correct docs, repo, and first sample
platforms: [windows, linux]
source_priority:
  - stereolabs_official_docs
  - stereolabs_official_github
  - official_samples
  - community_repos
last_reviewed: 2026-03-23
---
```

## File dependencies

This routing map depends on:
- `README.md`
- `02_windows-only.md`
- `03_unity.md`
- `04_ai-capabilities.md`
- `05_robotics.md`
- `08_open-source-ecosystem.md`
- `07_sources.md`


## Intent: VR passthrough, Oculus, or headset compatibility

Use first:
- `10_oculus-and-vr.md`

Then inspect:
- the official headset compatibility support article
- current Unity docs
- `zed-oculus` only if implementation history or sample-level detail is needed

Typical user asks:
- Which VR headsets work with ZED Mini passthrough?
- Can I use ZED Mini with Oculus?
- Is Quest supported?
- Is `zed-oculus` still the right place to start?

Expected outputs:
- compatibility summary
- PC-tethered vs standalone distinction
- SteamVR / WMR caveat
- current-path vs legacy-sample recommendation
