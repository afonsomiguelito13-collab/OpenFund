# OpenFund

OpenFund is a small, offline-first Android app for tracking **simulated savings goals**.

Create a goal, record an amount you have set aside, and watch its progress. When the saved amount reaches the target, OpenFund marks the goal as completed. Completed goals can be archived and restored.

> **Important:** OpenFund is a personal savings tracker only. It does not hold, transfer, verify, or manage real money, and it does not connect to banks or payment services.

## Features

- Create savings goals with a name and target amount.
- Record deposits using euros (EUR) in the Portuguese locale or Brazilian reais (BRL) in the Brazilian locale.
- View saved amounts and progress bars.
- Get a completion status when a goal reaches its target.
- Archive completed goals and restore them later.
- Keep goal data locally on the device using Android SharedPreferences.
- Use the app without an account or a backend server.

## Technology

- Kotlin
- Native Android UI with Jetpack Compose and Material 3
- Local persistence with SharedPreferences

## Requirements

- Android Studio or an Android-compatible Gradle environment
- JDK 21
- Android SDK platform 37
- Android device or emulator running Android 8.0 (API 26) or newer

## Build

From the project root:

```bash
gradle assembleDebug --no-configuration-cache
```

The debug APK is generated at:

```
app/build/outputs/apk/debug/app-debug.apk
```

## Privacy and data

Goal information is stored locally on the device. The app does not require an account or a remote database. Uninstalling the app or clearing its storage can delete locally saved goals. Opening the project's GitHub page uses an external browser and requires an internet connection.

See the in-app Privacy screen for the app's privacy summary.

## Project status

OpenFund is an independent project under development. Features, interface details, and build requirements may change.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
