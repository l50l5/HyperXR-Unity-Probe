# Android Guest XR — public research direction

Updated: 2026-11-30
Status: design and limited foundation experiments; **not a device-verified product**.

## Purpose
A new independent platform is being investigated: an ordinary Android host APK provides low-latency headset tracking, spatial home, final stereo optical correction and fault-safe presentation, while a **replaceable, customizable Android guest** is intended to handle APK installation, Android task/window lifecycle, and guest policy services.

The first implementation candidates include Wayondroid's rootless engine and Waydroid's task/window/HWComposer experience. These are research references, not claims of complete integration. No single component should be inferred to run arbitrary Play Store VR games; legacy VR SDKs and OpenXR apps require individual runtime, tracking, optics and graphics compatibility analysis.

## Why this public repository remains unchanged
This Unity probe contains prior experiments and may serve as comparative evidence. The new effort does **not** need to inherit it, and neither the old probe's code nor its binaries have been replaced here. Future work must not confuse Unity APK build success with XR device proof.

## Safety and provenance
- Do not copy private research branches, closed materials, signing keys, ROM images or user data into this public repository.
- Reuse candidates only from verified, pinned commits with relevant code audit and genuine build/device evidence.
- Product/guest boot performance, per-app spatial surfaces and VR headset compatibility remain unverified until their own experiments.
