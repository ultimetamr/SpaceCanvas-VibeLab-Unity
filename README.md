# SpaceCanvas for PICO Vibe Lab

SpaceCanvas is a spatial room-planning application for PICO headsets. It lets users arrange a room with 3D furniture and decor, move, rotate and scale selected objects, switch viewpoints, and save or open layouts.

This repository contains the Unity-generated Android Gradle export prepared for PICO Vibe Lab. The Gradle project is at the repository root. The original Unity project is maintained separately at [ultimetamr/SpaceCanvas](https://github.com/ultimetamr/SpaceCanvas).

## Release configuration

- Unity version 6000.6.11f1
- Application ID `com.ultimetamr.spacecanvas`
- Application version `0.3.4` with version code `7`
- Minimum Android SDK 29 and target SDK 36
- IL2CPP with the `arm64-v8a` ABI
- The precompiled `libil2cpp.so` is included under `unityLibrary/src/main/jniLibs/arm64-v8a/`

## Build

Use a Gradle 9.3.1 command-line installation and a local Android SDK, NDK and JDK 17. PICO Vibe Lab builds this repository from its root with `:launcher:assembleRelease`.

The generated APK is written to `launcher/build/outputs/apk/release/launcher-release.apk`. Build output, local SDK configuration and the large intermediate IL2CPP source project are intentionally excluded from Git.

This is a Unity-exported Gradle project. Do not use Android Studio for export, build or test work. Use Unity and Gradle command-line tools.

## Validation record

The Release APK was installed and launched on PICO Emulator 6.0.0 with PICO CLI. On first launch, the spatial-data permission had not yet been granted and the screen showed a loading ring. After the user granted permission, the main workspace, model collection, inspector and editing toolbar appeared. The raw emulator capture is 2160×2158 and does not meet Vibe Lab's 2560×1440 detail-image requirement. The 0.3.4 Gradle packaging build reused the previously exported IL2CPP runtime because Unity batch mode exited with code 1 before exporting a fresh runtime. Logcat also reported `PassthroughFB: Passthrough effect data is NULL!`; this did not prevent the workspace from appearing after permission was granted. The build and emulator checks used command-line tools and PICO CLI, with no Android Studio.

See [PICO Vibe Lab requirements](https://developer.picoxr.com/document/distribute/pico-vibelab-requirements/) for the current upload rules.
