# 2048 (Jetpack Compose)

This repo contains a complete 2048 game implemented with Jetpack Compose and Material 3. It supports smooth swipe gestures, animations, haptic feedback, win/lose overlays, score and persistent best score.

## Prerequisites
- Android Studio Giraffe or newer
- Gradle 8.11.x (via wrapper)
- Java 17 or Java 21 to run Gradle itself (important!). Do NOT run Gradle with Java 25 yet.

## Why Java 17/21?
Gradle Kotlin DSL scripting toolchain (and embedded Kotlin compiler) currently fails under JDK 25 with an `IllegalArgumentException: 25`. Use JDK 17 or 21 to run Gradle and the build will succeed.

## Quick start (Windows, cmd.exe)
1. Ensure JAVA_HOME points to JDK 17 or 21, and PATH contains `%JAVA_HOME%\bin` before other Java entries.

```bat
setx JAVA_HOME "C:\Program Files\Java\jdk-17"
setx PATH "%JAVA_HOME%\bin;%PATH%"
```

Alternatively, pick Android Studio's bundled JBR as Gradle JDK:
- Android Studio > File > Settings > Build, Execution, Deployment > Gradle > Gradle JDK > choose Embedded JDK (17/21).

2. Build APK:
```bat
cd /d D:\MyApplication
gradlew.bat assembleDebug --no-daemon
```

3. Install to device (USB debugging enabled):
```bat
adb install -r app\build\outputs\apk\debug\app-debug.apk
```

## Run from Android Studio
- Open the project, choose a device, click Run.

## Notes
- Min SDK 24, target/compile 35
- Compose Compiler Extension 1.7.3 (works with Kotlin 2.0.21)
- Uses Material 3, Activity Compose, runtime-saveable

## Customization
- App name: `app/src/main/res/values/strings.xml`
- Icons: replace `app/src/main/res/mipmap-*` assets
- Theme: current is Material Components XML theme; for full M3 theming, migrate to Compose Material 3 Theme.

