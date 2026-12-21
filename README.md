# Android Contact Management Lab

Academic Android Studio Lab 2 project using a Gradle Kotlin DSL workspace.

**Repository:** `android-contact-management-lab`  
**Technology:** Java 8, Android SDK 34 (min SDK 24), Gradle Kotlin DSL, AndroidX, Material, Glide  
**Visibility:** Public  

**Project status:** Historical Android exercise.

## Scope and learning outcomes

- Main, contact, add and update activities declared in Android manifest; AndroidX, Material and Glide dependencies.

## Project workflow

MainActivity → contact/detail screen → add/update activities; resources and manifest define the UI.

## Repository structure

- [`Lab2-master/app`](Lab2-master/app)
- [`Lab2-master/build.gradle.kts`](Lab2-master/build.gradle.kts)
- [`Lab2-master/settings.gradle.kts`](Lab2-master/settings.gradle.kts)
- [`Lab2-master/gradlew`](Lab2-master/gradlew)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Open `Lab2-master` in Android Studio, sync Gradle with the compatible Android SDK/JDK, and run on an emulator or authorized test device.

### Build debug APK

```bash
cd Lab2-master
./gradlew assembleDebug
```

On Windows, use the wrapper batch file if available, or Android Studio's Gradle task. The project declares Java 8 source compatibility, SDK 34, and minimum SDK 24. Choose the JDK compatible with its Android Gradle Plugin.

## Maintenance and limitations

The manifest and Gradle targets are documented above; actual runtime compatibility and behavior are not verified.

## Verification checklist

Sync Gradle, assemble a debug build and use an emulator with synthetic contacts; check main, contact, add and update navigation. Actual persistence behavior requires testing.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
