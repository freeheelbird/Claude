# Using ZED Mini with a Windows computer alone

## Bottom line

Yes — the ZED Mini can be used directly with a Windows PC **without** Unity, ROS, Jetson, or a robot. The main path is:

1. connect the camera by USB 3
2. install the **ZED SDK for Windows**
3. use the included **ZED Tools** to verify hardware and explore features
4. build code with **C++**, **Python**, **C#**, or **C** on Windows

## Current Windows support noted in official sources

### SDK availability

The current SDK download page lists **ZED SDK 5.2.2** with **Windows 10/11** installers.

### Windows installation flow

The Windows installation guide says:
- install the ZED SDK for Windows
- install CUDA if the installer prompts for it or do it manually
- restart the computer after install so environment variables are updated

## Windows-only “no-code” workflow

A Windows machine can already do useful work before any coding.

### ZED Tools available on Windows

The official tools page lists these tools for Windows and Linux:
- **ZED Explorer** — raw video feed, camera controls, SVO recording, RAW calibration access
- **ZED Studio** — multi-camera viewer, recording, playback, streaming
- **ZED Depth Viewer** — depth map and point cloud visualization
- **ZED Sensor Viewer** — IMU and sensor monitoring
- **ZEDfu** — spatial mapping / reconstruction demo
- **ZED Diagnostics** — hardware and software health checks
- **ZED Calibration** — recalibration for special use cases

### Why this matters

This means a Windows-only setup can already be used for:
- verifying USB connectivity
- testing image and depth output
- recording SVO data for later replay
- inspecting point clouds
- testing IMU output
- trying spatial mapping without writing a full app

## ZED Studio on Windows

The ZED Studio page says that on Windows:
- it appears in the Start menu under the ZED SDK folder
- it can also be run from:
  - `C:\Program Files (x86)\ZED SDK\tools\ZED Studio.exe`

It supports:
- live camera preview
- multiple camera feeds
- changing video resolution and frame rate
- changing camera image settings
- SVO recording and replay
- local streaming

## Windows coding paths

### Python

The Python API docs say Windows is supported and the basic runtime entry point is:

```python
import pyzed.sl as sl
```

Python setup notes from the docs:
- Python 3.6+ x64
- Cython
- NumPy
- optional OpenCV Python
- optional PyOpenGL
- Windows install helper script lives under the ZED SDK installation folder

This is likely the fastest path for:
- exploratory scripts
- computer vision tests
- integrating external AI models
- saving quick prototypes into reusable tooling

### C++

The Windows C++ build docs say:
- build with **CMake**
- use **Visual Studio** on Windows
- compile for **64-bit**

This is the strongest path for:
- high-performance native apps
- production tools
- direct SDK integration with full control

### C#

The C# docs say the Windows path uses:
- Visual Studio
- CMake support for the samples
- a NuGet package wrapping the ZED SDK C wrapper and .NET interface

This is useful for:
- .NET-based desktop tools
- Windows-centric integration work
- applications that want managed-code ergonomics but still use the SDK

## Recommended Windows-only first-run sequence

### Minimal validation sequence

1. Plug ZED Mini into USB 3.x
2. Install the current Windows ZED SDK
3. Restart Windows after installation
4. Open **ZED Studio** or **ZED Explorer**
5. Confirm:
   - the camera is recognized
   - live video is visible
   - frame rate is stable
   - IMU data is visible in sensor tools
6. Open **ZED Depth Viewer** to confirm depth/point cloud
7. Record an **SVO** file for repeatable testing

### Suggested first code sequence

1. Run **Hello ZED**
2. Run image capture
3. Run depth sample
4. Run positional tracking sample
5. Run spatial mapping sample
6. Try Python or C# bindings only after the camera + SDK are verified in the tools

## What “Windows alone” can realistically do well

- live stereo video access
- depth viewing
- point cloud viewing
- motion tracking
- body tracking experiments
- object detection experiments
- SVO recording and replay
- Unity development on the same Windows machine
- custom Python / C++ / C# application development

## What Windows-only is less ideal for

- mainstream ROS 2 robotics deployment
- Isaac ROS pipelines
- the deepest robotics examples from the vendor docs

Those richer robotics paths are documented primarily around **Ubuntu 22.04 + ROS 2 Humble + CUDA/NVIDIA**.

## Best recommendation for your docs/agent workflow

If the immediate goal is fast learning, your first agent/skill should target this exact workflow:
- “Set up ZED Mini on Windows and verify camera, depth, IMU, and SVO recording.”

That is the lowest-friction starting point and creates a stable foundation for Unity and AI work later.

## Sources

- https://www.stereolabs.com/developers/release
- https://www.stereolabs.com/docs/development/zed-sdk/windows
- https://www.stereolabs.com/docs/development/zed-tools
- https://www.stereolabs.com/docs/development/zed-tools/zed-studio
- https://www.stereolabs.com/docs/development/python/install
- https://www.stereolabs.com/docs/development/python/run
- https://www.stereolabs.com/docs/development/cpp/windows
- https://www.stereolabs.com/docs/development/csharp/use
- https://www.stereolabs.com/docs/tutorials/hello-zed
