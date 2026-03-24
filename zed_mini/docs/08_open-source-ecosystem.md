# Open-source ecosystem, samples, and where each piece fits

Generated: 2026-03-23

## Why this file exists

The official docs explain what the ZED Mini can do.
This file explains **where the working code and open-source entry points live** so the research pack is easier to turn into:
- Codex skills
- GitHub Copilot workspace notes
- Claude project knowledge
- internal setup or routing agents

## High-level conclusion

The Stereolabs ecosystem is not one single repo.
It is a **family of repos** with different purposes:
- core SDK and perception APIs
- language bindings
- Unity integration
- ROS 2 integration
- ROS 2 examples
- low-level camera capture
- Docker and simulation helpers

For a ZED Mini workflow, the most important repo families are:
1. `zed-sdk`
2. `zed-python-api`
3. `zed-unity`
4. `zed-ros2-wrapper`
5. `zed-ros2-examples`
6. `zed-open-capture`

## Official GitHub organization map

The Stereolabs GitHub organization currently highlights these repos as especially important:
- `zed-sdk` — core spatial perception framework
- `zed-ros2-wrapper` — ROS 2 integration
- `zed-docker` — Docker images for the SDK
- `zed-unity` — Unity plugin
- `zed-open-capture` — low-level open capture library
- `zed-python-api` — Python API

Additional actively updated repos in the organization also include:
- `zed-gstreamer`
- `zed-isaac-sim`
- `zed-ros2-description`
- `zed-ros2-examples`
- `zed-c-api`

## What each repo is for

### `zed-sdk`

Use this as the main conceptual center.
If someone asks, “What can ZED Mini do?”, this is the repo family closest to the official answer.

Use when you need:
- core camera access
- depth
- tracking
- mapping
- object detection
- body tracking
- official API expectations

### `zed-python-api`

Use this when the goal is rapid scripting, Python AI experiments, or quick desktop prototypes.

Best fit:
- Windows research scripts
- sample-to-tool conversion
- custom detector experiments
- data capture and validation helpers

### `zed-unity`

Use this when the goal is MR, passthrough, scene understanding, or Unity-native application work.

Best fit:
- Windows + Unity
- AR/MR prototypes
- body tracking in Unity
- spatial mapping in Unity
- object placement and mixed-reality scenes

### `zed-ros2-wrapper`

Use this when the project becomes a robotics integration problem.

Best fit:
- ROS 2 camera bring-up
- publishing images, depth, point clouds, sensors, detections, and skeletons
- localization / mapping integration
- robot-mounted camera configurations
- multi-camera robot deployments

### `zed-ros2-examples`

Use this after `zed-ros2-wrapper` is working.

Best fit:
- RViz2 visualization
- Foxglove layouts
- subscription tutorials
- multi-camera examples
- ArUco-assisted localization
- depth-to-laserscan conversion
- robot integration examples

### `zed-open-capture`

Use this only when you specifically need **low-level capture**.

This is not the same thing as “the normal ZED SDK path.”
It is a separate open-source library for lower-level access to raw camera and sensor data.

Best fit:
- Linux-native capture workflows
- custom raw-frame pipelines
- non-CUDA capture scenarios
- embedded or special data acquisition tools
- advanced users who need lower-level control than the full SDK path

Not the best fit for:
- a simple Windows-only first project
- a Unity-first workflow
- standard ZED Mini evaluation on Windows
- the normal official robotics/tutorial onboarding path

## What the official samples page tells us

The Stereolabs samples page is an important routing page.
It says:
- the ZED SDK provides multiple code examples
- the code examples can be found on the Stereolabs GitHub page
- tutorials are recommended before deeper sample use

The samples/tutorals coverage is broad and spans:
- C++
- Python
- C#
- C API
- ROS 2
- Unity
- Unreal Engine 5
- GStreamer
- Live Link

That matters for agent design because the **sample system is already organized by problem domain**.
You do not need to invent your own taxonomy from scratch.

## Open Capture details that matter

The ZED Open Capture docs and README position it as:
- a low-level camera driver / capture API for the ZED stereo family
- supporting ZED, ZED Mini, and ZED 2-family USB cameras
- giving access to raw video frames, calibration data, camera controls, and raw sensor data
- providing sensor/video synchronization
- not requiring CUDA

The docs also show important constraints:
- tested on Linux
- requires Linux setup pieces such as udev rules
- requires GCC, CMake, HIDAPI/LIBUSB, and optionally OpenCV for examples
- not compatible with GMSL2 devices such as the ZED X family

### Practical interpretation

For this research pack, Open Capture should be treated as:
- a **Linux advanced option**
- useful for custom pipelines and low-level capture agents
- not the primary route for Windows-first ZED Mini use

## ROS 2 wrapper details that matter

The current `zed-ros2-wrapper` repo is positioned as the main ROS 2 package set for ZED cameras.
It currently documents support around:
- Ubuntu 20.04 / 22.04 / 24.04
- ROS 2 Foxy / Humble / Jazzy
- ZED SDK 5.2
- CUDA dependency
- colcon-based builds

It explicitly lists access to:
- rectified and unrectified images
- depth data
- colored point clouds
- position and mapping
- optional GNSS data fusion
- sensor data
- detected objects
- human skeleton data

### Practical interpretation

This confirms the earlier conclusion from the main research pack:
- robotics is a strong ZED Mini use case
- but the **official advanced robotics path is Linux + ROS 2**, not Windows-only

## ROS 2 examples details that matter

The `zed-ros2-examples` repo is important because it shows what Stereolabs itself considers the next step after wrapper installation.

It includes:
- RViz2 display examples
- Foxglove layouts
- subscription tutorials for images, depth, and pose/odometry
- multi-camera examples
- robot integration tutorials
- ArUco localization examples
- depth-to-laserscan conversion examples
- a benchmark tool for topic statistics

### Practical interpretation

If the goal becomes robotics, a useful agent sequence is:
1. install `zed-ros2-wrapper`
2. validate a single camera node
3. open `zed-ros2-examples`
4. choose the first example by robot or visualization need

## About the old ROS wiki link

The legacy ROS wiki page is still a recognizable historical pointer, but for current implementation work the GitHub repo and official Stereolabs ROS 2 docs are better primary references.

## About the GitHub topic scan

The `zed-camera` GitHub topic page currently appears lightly used / not strongly curated.
That makes it a weak primary discovery source.

Better discovery anchors are:
- the official Stereolabs GitHub organization
- the official docs samples page
- `zedsdk` / `zed` adjacent topic searches
- broader robotics/computer-vision topic areas such as stereo vision, perception, or depth estimation

## Recommended skill and agent implications

### Add one new skill

Suggested new skill:
- `zed_repo_router`

Purpose:
- route a question to the right repo and docs slice before implementation starts

Inputs:
- project goal
- platform
- runtime language
- whether robotics is required
- whether raw capture is required

Outputs:
- best repo(s) to inspect first
- best doc sections to pair with the repo
- first sample/tutorial to run
- warnings about Linux-only or ROS-first paths

### Add one new internal rule

When a future agent sees these intents, route like this:
- “Windows setup” → `02_windows-only.md`
- “Unity app / passthrough / MR” → `03_unity.md` + `zed-unity`
- “object detection / body tracking / AI” → `04_ai-capabilities.md` + `zed-sdk` / `zed-python-api`
- “robot / ROS 2 / localization / multi-camera” → `05_robotics.md` + `zed-ros2-wrapper` + `zed-ros2-examples`
- “raw frames / low-level camera control / non-CUDA capture” → this file + `zed-open-capture`

## Recommended local folder follow-up

If you later convert this into reusable project knowledge, a clean next structure would be:

- `docs/`
- `skills/zed_mini_windows_setup.md`
- `skills/zed_mini_unity_setup.md`
- `skills/zed_repo_router.md`
- `skills/zed_robotics_path_selector.md`
- `prompts/zed_research_router.md`

## Sources

- https://github.com/stereolabs
- https://www.stereolabs.com/docs/samples
- https://github.com/stereolabs/zed-open-capture
- https://github.com/stereolabs/zed-open-capture/blob/master/README.md
- https://stereolabs.github.io/zed-open-capture/
- https://github.com/stereolabs/zed-ros2-wrapper
- https://github.com/stereolabs/zed-ros2-examples
- https://wiki.ros.org/zed-ros-wrapper
- https://github.com/topics/zed-camera


### `zed-oculus`

Use this as a **historical / legacy mixed-reality sample** rather than as the main current onboarding path.

Best fit:
- studying older Oculus Rift passthrough architecture
- understanding why ZED Mini was favored over the wider-baseline ZED for headset comfort
- C++ sample review for stereo rendering to a PC VR headset

Not the best fit for:
- a new Unity-first mixed-reality project
- a general “what headsets are supported today?” answer
- current SDK compatibility decisions without checking the latest docs

## Oculus / VR-specific routing note

The support article and `zed-oculus` repo are useful, but they serve different purposes:
- the support article is the better source for official headset-family compatibility language
- `zed-oculus` is the better source for sample-level implementation clues

When an agent sees “Oculus,” “Rift,” “VR passthrough,” or “headset compatibility,” it should check:
1. `10_oculus-and-vr.md`
2. current Unity docs if the user wants a present-day build path
3. `zed-oculus` only if sample-level implementation detail is needed
