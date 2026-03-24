# ZED Mini research index

Generated: 2026-03-23
Updated: v3 with Oculus / VR passthrough notes and formal agent scaffolding

This folder is a research pack for the **Stereolabs ZED Mini** that is organized so it can be reused by:
- Codex
- GitHub Copilot
- Claude
- future internal agents and skills

## What this pack is for

This pack focuses on five questions:
1. How to use the ZED Mini with a **Windows computer alone**
2. How to use it with **Unity**
3. What **AI capabilities** the ZED SDK exposes
4. What **robotics applications** and integration paths it supports
5. What **VR / Oculus passthrough** paths exist, and which ones are current vs historical

It is written as an **agent-readable note set** rather than as marketing notes.

## File map

- [01_overview.md](./01_overview.md) — camera overview, current positioning, fast takeaways
- [02_windows-only.md](./02_windows-only.md) — Windows-only setup, tools, APIs, and suggested first workflows
- [03_unity.md](./03_unity.md) — Unity plugin, setup path, capabilities, and version caveats
- [04_ai-capabilities.md](./04_ai-capabilities.md) — depth, tracking, object detection, body tracking, custom AI integration
- [05_robotics.md](./05_robotics.md) — ROS 2, Isaac ROS, mapping, localization, robot integration
- [06_agent-skill-pack.md](./06_agent-skill-pack.md) — agent / skill design notes and chunking ideas
- [07_sources.md](./07_sources.md) — source map used for this pack
- [08_open-source-ecosystem.md](./08_open-source-ecosystem.md) — official repos, samples, Open Capture, ROS 2 examples, and ecosystem fit
- [09_agent-routing-map.md](./09_agent-routing-map.md) — retrieval and routing guide for future ZED Mini skills and agents
- [10_oculus-and-vr.md](./10_oculus-and-vr.md) — official headset compatibility notes, Unity/Unreal passthrough scope, and the legacy `zed-oculus` sample

## Recommended reading order

For product understanding:
1. `01_overview.md`
2. `02_windows-only.md`
3. `03_unity.md`
4. `10_oculus-and-vr.md`
5. `04_ai-capabilities.md`
6. `05_robotics.md`

For turning this into AI tooling:
1. `06_agent-skill-pack.md`
2. `08_open-source-ecosystem.md`
3. `09_agent-routing-map.md`
4. `07_sources.md`

## Canonical summary

The ZED Mini is currently positioned by Stereolabs as a **lightweight depth camera for mixed reality and robotics**. It connects by **USB** to a host computer, includes a **6DoF IMU**, and is supported by the **ZED SDK**, which provides camera access, depth, tracking, mapping, object detection, body tracking, and integrations including **Unity** and **ROS 2**. A separate VR / passthrough track exists for PC-tethered headsets, but the official headset-compatibility article and the `zed-oculus` sample should be treated carefully: they are useful for understanding the historical mixed-reality workflow, but they do not replace current plugin and SDK validation.

## Agent-ingestion notes

This pack is intentionally structured with:
- short declarative facts
- practical setup sequences
- caveats and version notes
- source lists at the end of each file
- separation between Windows-only, Unity, AI, robotics, and VR concerns

This makes it easier to turn into:
- a setup agent
- a Unity integration skill
- an object-detection skill
- a ROS 2 bring-up guide
- a VR passthrough compatibility checker
- a research assistant that answers “what can ZED Mini do?”
