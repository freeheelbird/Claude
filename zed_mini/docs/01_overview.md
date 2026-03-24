# ZED Mini overview

## Current product positioning

The official store page currently describes the **ZED Mini Stereo Camera** as a **lightweight depth-sensing camera for mixed reality and robotics**.

## Key facts captured from the official product page

- Product name: **ZED Mini Stereo Camera**
- Current listed price on the store page at research time: **$399**
- Positioning: **mixed reality and robotics**
- Main claims:
  - ultra-depth sensing
  - motion tracking
  - compact design
  - intended for augmented reality, 3D mapping, and robotics
- Hardware highlights listed on the page:
  - built-in **6DoF IMU**
  - **HD depth sensing** with **Ultra mode**
  - **6.3 cm eye separation**
  - **aluminum frame**
  - **USB Type-C**
  - supported by the **ZED SDK**

## Windows-relevant product facts

The store page lists separate requirements for general SDK usage and for AR-style usage.

### System requirements for SDK

- dual-core 2.3 GHz or faster processor
- 4 GB RAM or more
- USB 3.0

### System requirements for AR

- quad-core 3.0 GHz or faster processor
- 8 GB RAM or more
- NVIDIA GTX 2070 or higher
- Windows 11 or Linux
- USB 3.0

## Box contents

The current page says the box includes:
- 1 × ZED Mini
- 1 × USB 3.0 Type-C to Type-A cable, 4 m
- 1 × USB 3.0 Type-C to Type-A cable, 1.5 m

## Practical meaning

### Best-fit use cases

The ZED Mini looks best suited to:
- PC-connected mixed reality prototypes
- short-range depth sensing
- indoor mapping and scene understanding
- robotics experiments where the compute stays on the host machine
- vision + IMU projects that need tracking, not just stereo video

### Less-obvious but important point

The camera is only one part of the platform. The actual usable feature set comes from the **ZED SDK**, which is where depth, tracking, mapping, object detection, body tracking, ROS 2 integration, Unity integration, and tools live.

## Fast takeaways

- If the goal is **Windows-only prototyping**, the ZED Mini is usable directly through the Windows ZED SDK.
- If the goal is **Unity mixed reality**, the official Unity plugin is the main path.
- If the goal is **robotics**, the camera is relevant, but the strongest ecosystem support is centered around **Linux/ROS 2/NVIDIA**, not Windows-only robotics.
- If the goal is **AI**, the interesting value is not just camera input, but the SDK’s depth, tracking, body tracking, object detection, and custom detector workflows.

## Suggested next questions for later research

- What are the current supported output resolutions and frame rates specifically for the ZED Mini in the 2026 docs?
- Which Unity plugin / ZED SDK combinations are formally validated together right now?
- Which AI features are fully supported on ZED Mini versus more strongly optimized for ZED 2 / ZED 2i / newer cameras?
- For robotics, when is ZED Mini the right camera versus ZED 2i or ZED X Mini?

## Sources

- https://www.stereolabs.com/store/products/zed-mini
- https://www.stereolabs.com/docs/cameras/zed-2
