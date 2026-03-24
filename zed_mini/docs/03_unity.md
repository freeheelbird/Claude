# Using ZED Mini with Unity

## Bottom line

The official Unity path is the **ZED SDK Plugin for Unity**.

The Unity docs say the plugin gives Unity access to:
- body tracking
- stereo video passthrough
- depth sensing
- positional tracking
- spatial mapping

The Unity docs also frame the plugin primarily around:
- mixed reality / AR applications
- passthrough experiences
- third-person or first-person camera setups
- green-screen / virtual production workflows

## Official setup path

The Unity getting-started page says the plugin is installed through the **Unity Package Manager** using the Git URL:

```text
https://github.com/stereolabs/zed-unity.git?path=/ZEDCamera/Assets
```

The page says the package includes:
- XR configuration assets
- editor scripts
- prefabs
- SDK bridge resources

## Prefabs and scene model

The Unity “Key Concepts & Scripts” page says the package includes camera rig prefabs such as:
- `ZED_Rig_Mono`
- `ZED_Rig_Stereo`

These prefabs replace the normal Unity camera with a rig that mixes Unity-rendered virtual content with ZED camera video.

## Unity capabilities relevant to ZED Mini

### Good fits

- mixed reality passthrough
- depth-aware occlusion
- spatial mapping for room awareness
- camera tracking / 6DoF alignment
- body tracking experiences
- interactive AR/MR prototypes

### Why ZED Mini makes sense here

Stereolabs’ own product positioning ties the ZED Mini strongly to:
- mixed reality
- tracking
- 3D mapping
- robotics

So Unity is not a side path — it is one of the main intended workflows.

## Version caveat to keep in mind

The current Unity getting-started page still references:
- Unity **2021.3 and newer**
- **ZED SDK 4.1**

But the current SDK download page shows **ZED SDK 5.2.2** as the latest release.

### Practical interpretation

This likely means one of these is true:
1. the Unity getting-started page is slightly behind the latest SDK release wording, or
2. the Unity plugin has its own compatibility cadence that should be verified before locking a production stack

### Recommendation

For future agent/skill creation, treat **Unity version compatibility** as a separate verification step and do not blindly assume that every latest SDK release is automatically the safest Unity target.

## Recommended first Unity experiments

### Experiment 1 — camera passthrough sanity check

Goal:
- verify that Unity can render live video from the ZED Mini
- confirm the rig prefab works in your environment

### Experiment 2 — positional tracking

Goal:
- verify camera motion maps correctly into the Unity scene
- confirm 6DoF alignment is stable enough for room-scale movement

### Experiment 3 — spatial mapping / occlusion

Goal:
- verify the scene mesh or spatial understanding is available
- test virtual object occlusion by real geometry

### Experiment 4 — body tracking

Goal:
- confirm skeleton or tracked body information is exposed inside Unity
- test avatar or interaction prototypes

## Good Unity questions for later research

- Which Unity versions are validated by the current GitHub package release?
- Does the current plugin documentation explicitly call out ZED Mini-specific caveats versus ZED 2/2i?
- Which sample scenes are the best starting points for ZED Mini rather than newer cameras?
- Which XR stack is most current now: OpenXR, OpenVR, Oculus integration, or another path?

## Best recommendation for your future skill design

Create one skill specifically for:
- **“Install and validate ZED Mini in Unity on Windows”**

That skill should:
- verify host GPU/CUDA readiness
- install the Windows SDK first
- add the Unity package by Git URL
- instantiate a ZED rig prefab
- confirm live passthrough and pose tracking
- record version numbers for reproducibility

## Sources

- https://www.stereolabs.com/docs/unity
- https://www.stereolabs.com/docs/unity/basic-concepts
- https://www.stereolabs.com/store/products/zed-mini
- https://www.stereolabs.com/developers/release
