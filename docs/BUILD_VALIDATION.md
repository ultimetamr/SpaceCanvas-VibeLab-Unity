# Build validation

Date 2026-12-30

Source Unity commit `3487f46c4e7e4ab56194f4939c2dab998ea12144`

## Checked settings

- Unity 6000.6.11f1
- Android IL2CPP
- `arm64-v8a` only
- Minimum SDK 29 and target SDK 36
- Application ID `com.spacecanvas.prototype`
- Version `0.3.3`, version code `6`
- Debug symbols disabled in the exported Gradle configuration

## Build results

- `:unityLibrary:buildIl2Cpp --rerun --no-daemon` succeeded
- `:launcher:assembleRelease --no-daemon` succeeded
- Release APK size was 84,974,175 bytes
- `libil2cpp.so` size was 74,111,200 bytes and `llvm-readelf` reported ELF64 AArch64

The build reported Gradle deprecation warnings and an SDK XML version warning. They did not prevent APK generation. Unity also reported one missing-script warning on the PICO SDK's `PipelineExecuteAfter.prefab`. The Release APK has not been visually checked in the PICO emulator in this validation.

The precompiled `libil2cpp.so` is retained for the PICO cloud build. Intermediate build output, symbol files, local SDK configuration and `Il2CppOutputProject` are excluded from the repository.