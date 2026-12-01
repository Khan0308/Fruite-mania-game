# Fruit Match Mania — Native Android Project

Fruit Match Mania is a native Android match-3 puzzle game built with Kotlin and Jetpack Compose. The Android application ID is `com.fruitmatchmania.game`.

## Build an installable debug APK with GitHub Actions

1. Upload the **contents** of this project folder to the root of a GitHub repository (the root must contain `settings.gradle.kts`, `build.gradle.kts`, `gradle/`, and `app/`).
2. Commit the files to the `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build Fruit Match Mania Android APK** and choose **Run workflow** (or push to `main`).
5. Wait for the workflow to finish successfully.
6. Open the completed workflow run and download the `Fruit-Match-Mania-Android-APK` artifact.
7. Extract the downloaded ZIP. It contains `app-debug.apk`.
8. Transfer `app-debug.apk` to your Android device and install it. Android may ask you to allow installation from that file manager/browser.

The workflow installs the Android SDK platform/build tools, runs the unit tests, builds the debug APK, verifies that the APK exists, and uploads it as an artifact. It deliberately does not use `android-actions/setup-android`, which was failing by attempting to install the obsolete SDK `tools` package.

## Local build (optional)

This project uses Gradle. With JDK 21, Android SDK platform 36, Android build-tools 36.0.0, and Gradle 9.3.1 installed, run:

```bash
gradle :app:testDebugUnitTest
gradle :app:assembleDebug
```

The APK output is:

`app/build/outputs/apk/debug/app-debug.apk`

## Notes

- This is a native Android/Kotlin project. Do not run `npm install`, `npm run build`, or Capacitor commands for this project.
- The debug build uses Android Gradle Plugin's standard debug signing configuration. No custom `debug.keystore` is required.
- A debug APK is suitable for direct installation and testing. A Play Store release requires a separately configured release signing key and release build.
- The GitHub Actions workflow and project configuration have been updated, but this ZIP has not been compiled in this environment. A successful GitHub Actions run is still required to verify the APK build.
