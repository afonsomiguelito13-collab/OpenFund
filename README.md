# OpenFund

OpenFund is an offline-first Android app for tracking **simulated savings goals**.

Create a goal, record an amount, and follow its progress. When the saved amount reaches the target, OpenFund marks the goal as completed. Goals can be archived and restored.

> **Important:** OpenFund is a personal savings tracker. It does not hold, transfer, verify, or manage real money, and it does not connect to banks or payment services.

## Features

- Create savings goals with a name and target amount.
- Record deposits in EUR (Portuguese locale) or BRL (Brazilian locale).
- View saved amounts and progress.
- Mark goals as completed when the target is reached.
- Archive and restore goals.
- Store goal data locally on the device.
- Use the core app without an account or backend.

## Technology

- Kotlin
- Native Android UI with Jetpack Compose and Material 3
- Local persistence with Android SharedPreferences

## Project structure

```
OpenFund/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/com/afonsomiguelito/openfund/
│           └── res/
├── .github/
├── AUTHORS.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Original creator

**OpenFund was originally created by [afonsomiguelito13-collab](https://github.com/afonsomiguelito13-collab).**

The original creator must continue to be credited when this project or substantial portions of its source are redistributed. Contributors may add their names to [AUTHORS.md](AUTHORS.md), but contributions do not change who originally created OpenFund.

## Contributing

Contributions, bug fixes, improvements, and independent forks are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

You may modify and redistribute the project under the MIT License. Keep the original copyright and license notices in copies or substantial portions of the software. A modified fork should clearly identify itself as a derivative and must not falsely claim to be the original OpenFund project.

## Requirements and build

The Android project build configuration and exact SDK requirements are defined in the Gradle files. From the project root, build a debug APK with:

```bash
gradle assembleDebug --no-configuration-cache
```

The APK is generated at:

```
app/build/outputs/apk/debug/app-debug.apk
```

## Privacy and data

Goal information is stored locally on the device. Clearing app storage or uninstalling the app can delete locally saved goals. Opening external links, such as the project GitHub page, uses the device's browser and requires an internet connection.

## License

OpenFund is licensed under the MIT License. See [LICENSE](LICENSE).
