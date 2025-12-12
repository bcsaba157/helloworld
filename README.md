# HelloWorld Android App

A basic Android Hello World application built with Gradle.

## Prerequisites

- Android SDK (API level 24 or higher)
- Java JDK 8 or higher
- Gradle (or use the included Gradle wrapper)

## Building the App

To build the app using the Gradle wrapper:

```bash
./gradlew build
```

To build an APK:

```bash
./gradlew assembleDebug
```

The APK will be generated at: `app/build/outputs/apk/debug/app-debug.apk`

To install on a connected device:

```bash
./gradlew installDebug
```

## Project Structure

- `app/src/main/java/com/example/helloworld/MainActivity.java` - Main activity
- `app/src/main/res/layout/activity_main.xml` - Main layout
- `app/src/main/res/values/strings.xml` - String resources
- `app/src/main/AndroidManifest.xml` - Android manifest

