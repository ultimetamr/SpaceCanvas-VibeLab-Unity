# Repository instructions

- Do not use Android Studio for Unity export, Android builds, installation or emulator checks. Use Unity command-line export, Gradle command-line builds, and PICO CLI or ADB where needed.
- Keep this repository as a Unity-generated Android Gradle export with `launcher` and `unityLibrary` at the root.
- Keep the precompiled `unityLibrary/src/main/jniLibs/arm64-v8a/libil2cpp.so` and the `arm64-v8a`-only configuration.
- The `buildIl2Cpp` task body is retained in `unityLibrary/build.gradle` and disabled for cloud builds. Do not delete the task body. PICO's cloud service cannot compile the Unity IL2CPP source project.
- Do not commit `local.properties`, machine-specific paths, APK/AAB files, Gradle build directories, debug symbols, or `unityLibrary/src/main/Il2CppOutputProject`.
- Do not add Gradle wrapper scripts to this Unity export. Use the Gradle version specified by `gradle/wrapper/gradle-wrapper.properties` for local command-line validation.
- Validate cloud readiness by running `:launcher:assembleRelease` after IL2CPP is precompiled and before removing generated build directories.