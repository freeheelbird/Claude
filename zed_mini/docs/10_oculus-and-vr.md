# Oculus, VR headsets, and ZED Mini passthrough

Generated: 2026-03-23

## Purpose

This file separates **VR / headset passthrough** from the broader Unity and robotics notes.

That matters because the ZED Mini has a very specific history:
- it was designed for mixed-reality passthrough with PC-tethered headsets
- Stereolabs has official headset-compatibility guidance
- there is also an older public sample repo called `zed-oculus`
- these are related, but they are **not the same thing**

## Official headset compatibility article

The Stereolabs support article says the Unity and Unreal plugins allow AR experiences with:
- Oculus Rift
- HTC Vive
- HTC Vive Pro
- Windows Mixed Reality headsets, excluding Microsoft HoloLens

It also says:
- the ZED Mini hardware was originally designed for Oculus Rift and HTC Vive
- Vive Pro needs a different mount
- WMR support is via **SteamVR**, not directly through Microsoft UWP
- Windows Mixed Reality for SteamVR must be installed
- standalone headsets such as Oculus Quest and Vive Focus are not supported in that workflow because the ZED SDK requires an NVIDIA GPU

## Practical interpretation of the compatibility article

### What it is good for

Use the support article to answer:
- which headset families Stereolabs explicitly named for ZED Mini passthrough
- whether WMR is a SteamVR path or a native UWP path
- whether standalone consumer headsets are part of the normal ZED Mini workflow

### What it is not good for

Do not treat that article as a full modern certification matrix.
The page includes language such as “Rift S, Valve Index — Coming Soon,” which suggests the article captures an earlier compatibility snapshot rather than a current complete product matrix.

So for agent design:
- use it as **historical official guidance**
- pair it with current Unity docs before making a present-tense recommendation

## The `zed-oculus` GitHub repo

The `stereolabs/zed-oculus` repo is a public sample titled **ZED Viewer for Oculus Rift**.

The README says:
- a **ZED Mini is required** for the best experience because using a full-size ZED introduces discomfort from the wider stereo baseline
- the sample displays ZED stereo video inside an **Oculus Rift**
- it works with **Oculus DK2 and CV1**
- it targets **Windows 64-bit**
- it was last tested with **ZED SDK 3.2.2**
- it requires the **Oculus SDK**, **CUDA**, **GLEW**, **SDL**, and a Visual Studio / CMake build flow

## Practical interpretation of `zed-oculus`

### What it is

`zed-oculus` is best treated as:
- an older but still informative mixed-reality sample
- proof that ZED Mini + Oculus Rift passthrough was a first-class use case
- a reference for low-level PC VR rendering and stereo display ideas

### What it is not

It is not the main modern onboarding path for most new users.
For most current work, the better starting point is:
- the official Unity plugin docs
- the current ZED SDK docs
- the current developers portal and sample hub

### Best use cases for the repo today

Use `zed-oculus` when you want to study:
- a direct PC VR rendering example
- an older C++ sample architecture
- how Stereolabs approached Oculus Rift integration at the sample level
- why ZED Mini, rather than the full-width ZED, was preferred for headset comfort

## Decision guide

### If your goal is modern Unity mixed reality

Start with:
- `03_unity.md`
- current Unity docs
- current ZED SDK + Unity plugin compatibility checks

### If your goal is historical Oculus Rift integration research

Start with:
- the support article
- `zed-oculus`
- current Unity docs only as a comparison point

### If your goal is standalone Quest-style deployment

This is not the normal ZED Mini path described by the support article.
The article explicitly says the consumer standalone workflow is blocked by the SDK’s NVIDIA GPU requirement in that context.

## Agent-ready retrieval rules

- Prefer the support article for headset-family compatibility statements.
- Prefer current Unity docs for present-tense project setup.
- Treat `zed-oculus` as a **legacy sample repo**, not as the main modern installation guide.
- Distinguish **PC-tethered headset passthrough** from **standalone VR headset deployment**.
- Distinguish **official compatibility language** from **repo-level sample prerequisites**.

## Suggested future research

- Look for a current Stereolabs page that explicitly updates Rift S / Index / newer headset status.
- Check whether the current Unity plugin documentation still references headset-specific workflows or has shifted toward generic XR support.
- Determine whether newer passthrough workflows rely more on Unity XR abstractions than on separate device-specific samples.

## Sources

- https://support.stereolabs.com/hc/en-us/articles/360011975694-Which-VR-headsets-are-compatible-with-AR-passthrough-via-ZED-Mini
- https://github.com/stereolabs/zed-oculus
