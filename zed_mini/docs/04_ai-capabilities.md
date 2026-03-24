# ZED Mini AI capabilities

## Bottom line

The interesting AI story is not only “the camera sees depth.” The ZED SDK exposes a stack of capabilities that combine:
- stereo vision
- IMU / motion data
- depth estimation
- positional tracking
- object detection
- body tracking
- custom detector ingestion
- 3D localization of externally detected objects

## Core AI / perception capabilities

### 1. AI-powered depth sensing

The depth modes documentation says the SDK provides multiple **AI-powered depth modes** and specifically describes `NEURAL` depth mode as AI-powered disparity estimation balancing accuracy and speed.

Practical meaning:
- depth is not just a raw stereo disparity output
- there are tunable modes for speed vs quality
- this matters for robotics, MR occlusion, and scene understanding

### 2. Positional tracking / VSLAM

The positional tracking docs say the ZED SDK uses **visual-inertial SLAM (VSLAM)** by fusing stereo vision with IMU data to estimate 3D position and orientation in real time.

This supports:
- pure VIO
- relocalization in known spaces
- room-scale or facility-scale tracking
- drift reduction through loop closure in newer modes

Practical meaning:
- the camera is not just a sensor feed
- it can become a perception + localization subsystem

### 3. 3D object detection and tracking

The object detection overview says the SDK uses AI / neural networks to detect objects and then uses depth + tracking to compute:
- 3D position
- 3D bounding boxes
- 2D masks
- 2D bounding boxes
- object tracking over time

The API docs also state that object detection requires a **ZED 2 / ZED 2i / ZED Mini**, and that sensors cannot be disabled when using the module.

Practical meaning:
- ZED Mini is part of the supported hardware set for this object-detection path
- object detection is fused with depth and motion, not only 2D inference

### 4. Body tracking

The body tracking docs say the SDK provides:
- 2D keypoints
- 3D keypoints
- local bone rotations
- multiple body formats:
  - `Body18`
  - `Body34`
  - `Body38`

Practical meaning:
- this is useful for interaction, motion analysis, human-aware robotics, avatar driving, and mixed reality

## Custom AI integration paths

### Custom detector ingestion

The custom detector docs say you can bring your own **2D bounding box detector** and feed detections into the SDK, which then computes:
- 3D positions
- 3D boxes
- masks
- object tracking

This is important because it means the SDK can act as a **3D enrichment layer** for your own model rather than forcing you to use only built-in detection classes.

### YOLO integration

The YOLO docs say ZED can be used with **YOLO models** in Python or C++, adding:
- 3D localization
- 3D bounding boxes
- tracking

### PyTorch integration

The PyTorch docs show a path where external neural networks can be combined with the ZED SDK to add **3D localization** of detected or segmented objects.

## AI capability stack by level

### Level 0 — perception only

- color video
- stereo video
- depth maps
- point clouds
- IMU data

### Level 1 — geometry and tracking

- camera pose
- visual-inertial odometry
- relocalization
- spatial mapping

### Level 2 — scene understanding

- object detection
- object tracking
- body tracking
- 2D/3D masks and boxes

### Level 3 — hybrid custom AI

- feed detections from your own model
- use ZED depth + tracking to lift 2D detections into 3D
- combine PyTorch / YOLO with ZED geometry

## Good project ideas specifically for AI tooling

### Windows-first ideas

- Python script that logs RGB + depth + IMU + pose
- custom YOLO detector with 3D box enrichment
- SVO-based offline evaluation runner
- body tracking visualizer

### Unity-first ideas

- body-tracked interactions
- spatially aware mixed reality
- 3D object anchors around real objects

### Robotics-first ideas

- obstacle / person detection with 3D localization
- navigation perception front-end
- map building with depth + VSLAM
- human-aware robot perception

## What to be careful about

- Some docs emphasize optimizations for newer cameras, so feature availability and performance can differ by camera model.
- The current official material mixes “supported” with “optimized”; an agent should not treat those as identical.
- For production planning, camera-model-specific validation should be kept as an explicit step.

## Best future skills to build from this

- `zed_depth_mode_selector`
- `zed_custom_detector_3d_enricher`
- `zed_body_tracking_prototyper`
- `zed_svo_offline_evaluator`
- `zed_windows_python_bootstrap`

## Sources

- https://www.stereolabs.com/docs/depth-sensing/depth-modes
- https://www.stereolabs.com/docs/positional-tracking/positional-tracking-modes
- https://www.stereolabs.com/docs/object-detection
- https://www.stereolabs.com/docs/object-detection/using-object-detection
- https://www.stereolabs.com/docs/object-detection/custom-od
- https://www.stereolabs.com/docs/body-tracking
- https://www.stereolabs.com/docs/yolo
- https://www.stereolabs.com/docs/pytorch
