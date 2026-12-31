# SunoPad Hear

Native Android app project for reading selected text aloud using a configurable SunoPad backend.

## Project source

The original Android Studio project was supplied as `SunoPad-Android-Hear.zip`. Its source includes Kotlin activities, Android resources, Gradle build files, and an APK workflow. The ZIP has not yet been committed to this repository.

## Build

Once the project files are placed in the repository root, run:

```bash
gradle assembleDebug --no-daemon
```

The debug APK is generated at `app/build/outputs/apk/debug/app-debug.apk`.

## Backend requirement

The app calls these backend endpoints:
- `POST /api/prepare-script`
- `POST /api/tts`

A reachable, published SunoPad server URL must be configured in the app before audio generation can work. Building the APK alone does not verify those backend endpoints.
