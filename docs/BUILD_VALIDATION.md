# Build and emulator validation

## Version 0.3.4 package and Gradle build

Date 2026-12-30

- Application ID `com.ultimetamr.spacecanvas`
- Version `0.3.4`, version code `7`
- Gradle 9.3.1 `:launcher:assembleRelease` succeeded
- APK size 84,974,255 bytes
- APK SHA256 `E25C663D154C55BB7E5EF4FC5039F58F70B8443F2CD079F2B46A71CF2B163ED6`
- `aapt` confirmed minSdk 29, targetSdk 36 and the `arm64-v8a` ABI. `apksigner verify` passed.
- The APK was installed on PICO Emulator 6.0.0. After the user approved the spatial-data permission, the main workspace, model collection, scene inspector and editing toolbar were visible. The PICO CLI screenshot is 2160×2158 and still needs a submission-ready 16:9 capture.
- Unity batch mode exited with code 1 immediately after loading the project path. This release reuses the previously exported IL2CPP runtime. Only Gradle package metadata and documentation assets changed in the Android export.
- Build and emulator steps used command-line tools and PICO CLI, with no Android Studio.

## Previous Unity export and IL2CPP precompile

Date 2026-12-30

Source Unity commit `3487f46c4e7e4ab56194f4939c2dab998ea12144`

### Checked settings

- Unity 6000.6.11f1
- Android IL2CPP
- `arm64-v8a` only
- Minimum SDK 29 and target SDK 36
- Application ID `com.spacecanvas.prototype`
- Version `0.3.3`, version code `6`
- Debug symbols disabled in the exported Gradle configuration

### Build results

- `:unityLibrary:buildIl2Cpp --rerun --no-daemon` succeeded
- `:launcher:assembleRelease --no-daemon` succeeded
- Release APK size was 84,974,175 bytes
- `libil2cpp.so` size was 74,111,200 bytes and `llvm-readelf` reported ELF64 AArch64

The build reported Gradle deprecation warnings and an SDK XML version warning. They did not prevent APK generation. Unity also reported one missing-script warning on the PICO SDK's `PipelineExecuteAfter.prefab`.

## PICO Emulator check for version 0.3.4

The 0.3.4 Release APK was installed and launched through PICO CLI on PICO Emulator 6.0.0. Before spatial-data permission was granted, the screen showed a loading ring. After the user granted permission, the main workspace, model collection, inspector and editing toolbar were visible. The app process stayed in the foreground and no AndroidRuntime fatal exception was found.

The app log repeatedly contained `PassthroughFB: Passthrough effect data is NULL!`, but this did not prevent the workspace from appearing after permission was granted. The raw PICO CLI capture is 2160×2158 and is not suitable as a Vibe Lab detail screenshot, which requires 2560×1440.

The repository retains the precompiled `libil2cpp.so`. Intermediate build output, symbol files, local SDK configuration and `Il2CppOutputProject` are excluded from Git.
