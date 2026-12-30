# SpaceCanvas for PICO Vibe Lab

SpaceCanvas is a spatial room-planning application for PICO headsets. It lets users arrange a room with 3D furniture and decor, move, rotate and scale selected objects, switch viewpoints, and save or open layouts.

This repository contains the Unity-generated Android Gradle export prepared for PICO Vibe Lab. The Gradle project is at the repository root. The original Unity project is maintained separately at [ultimetamr/SpaceCanvas](https://github.com/ultimetamr/SpaceCanvas).

## Release configuration

- Unity version 6000.6.11f1
- Application ID `com.spacecanvas.prototype`
- Application version `0.3.3` with version code `6`
- Minimum Android SDK 29 and target SDK 36
- IL2CPP with the `arm64-v8a` ABI
- The precompiled `libil2cpp.so` is included under `unityLibrary/src/main/jniLibs/arm64-v8a/`

## Build

Use a Gradle 9.3.1 command-line installation and a local Android SDK, NDK and JDK 17. PICO Vibe Lab builds this repository from its root with `:launcher:assembleRelease`.

The generated APK is written to `launcher/build/outputs/apk/release/launcher-release.apk`. Build output, local SDK configuration and the large intermediate IL2CPP source project are intentionally excluded from Git.

This is a Unity-exported Gradle project. Do not use Android Studio for export, build or test work. Use Unity and Gradle command-line tools.

## Validation record

The local IL2CPP precompile and Release Gradle build succeeded on 2026-12-30. The resulting APK was approximately 81 MB. Unity export logged one non-blocking missing-script warning for the PICO SDK prefab `PipelineExecuteAfter.prefab`. On 2026-12-30, the Release APK was installed and launched on PICO Emulator 6.0.0 with PICO CLI. The captured view showed a black screen with a loading ring while the app process remained active. Logcat repeatedly reported `PassthroughFB: Passthrough effect data is NULL!` and showed no AndroidRuntime fatal exception. Export and APK build succeeded, while the scene UI remains unverified in the emulator. PICO lists VST simulation as an emulator capability, so the current log does not establish whether the issue is emulator configuration or app passthrough initialization.

See [PICO Vibe Lab requirements](https://developer.picoxr.com/document/distribute/pico-vibelab-requirements/) for the current upload rules.