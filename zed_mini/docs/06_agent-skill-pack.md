# Agent and skill pack outline for Codex, GitHub Copilot, and Claude

## Goal

Turn the ZED Mini research into reusable AI helpers instead of leaving it as one large note dump.

## Recommended agent/skill split

### 1. `zed_mini_windows_setup`

#### Purpose
Guide a Windows user from unopened camera to validated SDK + tools + sample app.

#### Inputs
- Windows version
- GPU model
- CUDA status
- preferred language: Python / C++ / C#

#### Outputs
- step-by-step setup checklist
- validation log template
- next recommended sample to run

#### Source files
- `02_windows-only.md`
- `07_sources.md`

---

### 2. `zed_mini_unity_setup`

#### Purpose
Help a developer install and verify the Unity plugin and create the first working scene.

#### Inputs
- Unity version
- ZED SDK version
- target XR / MR use case

#### Outputs
- plugin install steps
- prefab selection recommendation
- scene validation checklist
- version caveat warnings

#### Source files
- `03_unity.md`
- `07_sources.md`

---

### 3. `zed_mini_ai_capability_advisor`

#### Purpose
Route a project idea to the right ZED feature set.

#### Inputs
- project goal
- runtime platform
- desired output: depth / pose / objects / bodies / map

#### Outputs
- recommended ZED modules
- probable language stack
- whether built-in or custom detector path is better
- whether Windows-only is enough

#### Source files
- `04_ai-capabilities.md`
- `05_robotics.md`

---

### 4. `zed_custom_detector_3d_skill`

#### Purpose
Help combine a custom detector with ZED depth and tracking.

#### Inputs
- model type: YOLO / custom bounding-box model / PyTorch
- target language: Python / C++ / ROS 2

#### Outputs
- integration strategy
- what ZED computes for you vs what your model must produce
- likely file and dependency layout

#### Source files
- `04_ai-capabilities.md`
- `07_sources.md`

---

### 5. `zed_robotics_path_selector`

#### Purpose
Decide whether a project should stay on Windows or move into ROS 2 / Linux / Isaac ROS.

#### Inputs
- robot type
- deployment OS
- whether ROS 2 is required
- whether GNSS/global localization is required

#### Outputs
- recommended stack
- migration advice
- robotics caveats

#### Source files
- `05_robotics.md`
- `07_sources.md`



---

### 6. `zed_repo_router`

#### Purpose
Route a ZED Mini question to the correct repo, docs slice, and first sample.

#### Inputs
- project goal
- platform: Windows / Linux
- runtime language
- whether robotics is required
- whether low-level capture is required

#### Outputs
- repo shortlist
- docs shortlist
- first sample/tutorial recommendation
- warnings about ROS-first or Linux-only paths

#### Source files
- `08_open-source-ecosystem.md`
- `09_agent-routing-map.md`
- `07_sources.md`

## Suggested note chunking for LLM retrieval

### Chunk A — Product + platform identity
Use from:
- `01_overview.md`

Best for questions like:
- What is the ZED Mini for?
- Is it aimed more at MR or robotics?

### Chunk B — Windows-only workflow
Use from:
- `02_windows-only.md`

Best for questions like:
- Can I use it without ROS?
- How do I validate the camera on Windows?

### Chunk C — Unity workflow
Use from:
- `03_unity.md`

Best for questions like:
- How do I install the Unity package?
- Which prefab do I start with?

### Chunk D — AI capabilities
Use from:
- `04_ai-capabilities.md`

Best for questions like:
- Can it do object detection?
- Can I use YOLO with it?
- Does it provide 3D body tracking?

### Chunk E — Robotics workflow
Use from:
- `05_robotics.md`

Best for questions like:
- Can I use ZED Mini on a robot?
- Is Windows okay or should I move to Ubuntu + ROS 2?

## Good system-prompt guidance for future agents

### Retrieval rules

- Prefer official Stereolabs docs first
- Separate **supported** from **optimized**
- Separate **Windows-only prototyping** from **Linux robotics deployment**
- Treat Unity compatibility as version-sensitive
- Treat camera-model-specific support as something to verify, not assume

### Guardrails

- Do not assume a latest SDK release automatically means latest Unity compatibility
- Do not present ROS 2 as a Windows-first path when official docs center Ubuntu 22.04
- Do not treat ZED Mini as interchangeable with every newer ZED model

## Suggested file naming if you later convert to skills

- `skill_zed_mini_windows_setup.md`
- `skill_zed_mini_unity_setup.md`
- `skill_zed_custom_detector_3d.md`
- `skill_zed_robotics_path_selector.md`
- `agent_zed_mini_research_router.md`

## Suggested metadata block pattern

You can add this header to future skill files:

```md
---
name: zed_mini_windows_setup
purpose: Validate and bootstrap ZED Mini on Windows
platforms: [windows]
languages: [python, cpp, csharp]
requires_gpu: true
source_priority:
  - stereolabs_official_docs
  - stereolabs_official_github
  - official_samples
last_reviewed: 2026-03-23
---
```

## Best immediate next skill to build

Build this one first:
- **`zed_mini_windows_setup`**

Reason:
- it has the fewest moving parts
- it creates a verified baseline
- later Unity, AI, and robotics skills can all depend on it


## Additional agent proposal

### Oculus / VR passthrough agent

Purpose:
- answer headset-compatibility questions
- distinguish current official guidance from older sample repos
- route Unity-first users away from legacy samples unless they explicitly need lower-level Oculus example code

Inputs:
- headset name
- target runtime: Unity, Unreal, native C++, unknown
- PC-tethered vs standalone goal

Main sources:
- `10_oculus-and-vr.md`
- support article
- Unity docs
- `zed-oculus` if historical implementation detail is requested
