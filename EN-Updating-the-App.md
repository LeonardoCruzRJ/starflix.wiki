Versão em português: [Atualizar o App](Atualizar-o-App)

The server installer does **not** update the Android app: you build the APK of the new version and install it over the old one, on the phone and on the TV. This page shows how to do that without losing the device's connection.

## Before you begin

- The server already updated ([Updating](EN-Updating)): it brings the app's new code in the `android/` folder
- The files `android/starflix.jks` and `android/keystore.properties`, **the same ones** used for the installed APK ([Building the APK](EN-Building-the-APK))
- JDK 17 and the Android SDK on the machine that builds
- Access to the phone and the TV (see [Phone App](EN-Phone-App) and [TV App](EN-TV-App))

> [!NOTE]
> The app does **not warn** that a new version exists, and neither does the server. Follow the releases in the [repository](https://github.com/LeonardoCruzRJ/starflix) and in the [Changelog](EN-Changelog).

## How the versions relate

The server and the app share the same numbering:

| Where | Field | Value in V697 |
|-|-|-|
| Server | `VERSION` in `config.py` (also in `/api/server-info`) | `1.0.697` |
| App | `versionName` in `android/app/build.gradle.kts` | `1.0.697` |
| App | `versionCode` on the same line | `697` |

The `versionCode` goes up with each version. Android only installs over the old one an APK whose `versionCode` is **equal or higher** than the installed one; to go back to an older version you must uninstall (or use `adb install -r -d`).

## Update

### 1. Update the server

Run the installer as in [Updating](EN-Updating). The `android/` folder is updated along with it. The `starflix.jks` and `keystore.properties` files are **not** versioned and stay where they were.

### 2. Build the new APK

At the project root:

```bash
./scripts/build_apk.sh
```

Since `keystore.properties` already exists, the script **reuses** the key and only builds. The result is `starflix.apk` at the root.

> [!IMPORTANT]
> If `android/keystore.properties` does not exist, the script creates a **new key**. An APK with a different key does **not** install over the old one. Before building, restore both files from your backup.

To check which version was generated:

```bash
grep -E 'versionCode|versionName' android/app/build.gradle.kts
```

### 3. Install on the phone

1. Take `starflix.apk` to the phone, as in the first installation ([Phone App](EN-Phone-App)).
2. Open the file and confirm the update.
3. Open StarFlix. It stays connected to the server.

### 4. Install on the TV

With adb, using `-r`, which **keeps the app's data**:

```bash
adb connect IP-DA-TV:5555
```

```bash
adb install -r starflix.apk
```

Expected output:

```text
Success
```

By sideload, open `starflix.apk` on the TV as the first time ([TV App](EN-TV-App)).

## What stays and what is lost

| Situation | Server, token and profile on the device |
|-|-|
| Install **over** (same key, `versionCode` equal or higher) | **Kept**: the device stays connected |
| **Uninstall** and install again | **Deleted**: reconnect the device ([Pairing and Devices](EN-Pairing-and-Devices)) |

The app does not use Android cloud backup (`allowBackup` is off): when you uninstall, the server, token and profile stored on the device are lost. The old device stays listed in **Connected TVs** or **Connected phones** until you revoke it.

On the TV, the **Play next** row is updated when you open the app after the update. The launcher only swaps the cached icon when the `versionCode` or the resources change.

## Change the signing key

If you lost `starflix.jks` or `keystore.properties`, the new version can only be installed by **uninstalling** the previous one:

1. Generate a new APK with a new key ([Building the APK](EN-Building-the-APK)).
2. Uninstall StarFlix from the device.
3. Install the new APK and connect the device again.
4. Revoke the old device in the connected list.

To uninstall from the TV with adb:

```bash
adb uninstall com.starflix.app
```

## Verification

- [ ] `build.gradle.kts` shows the `versionName` of the new version
- [ ] `adb install -r` ends with `Success`, or the phone confirms the update
- [ ] The app opens **without** asking to connect again
- [ ] Home loads and a video plays

To see the version installed on the TV:

```bash
adb shell dumpsys package com.starflix.app | grep versionName
```

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The new APK was signed with **another key** | Use the original `starflix.jks`, or uninstall first ([Change the signing key](#change-the-signing-key)) |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | The new APK has a **lower** `versionCode` than the installed one | Build the APK of the right version, or use `adb install -r -d starflix.apk` |
| Android refuses the update on the phone | Different key or installation blocked | Check the key; allow unknown apps for the app that opened the APK |
| The app asks to connect again | The app was uninstalled, or its data was cleared | Reconnect ([Pairing and Devices](EN-Pairing-and-Devices)) |
| The script created a new key without warning | `keystore.properties` was not in `android/` | Restore both files from backup and build again |
| The TV icon did not change | The launcher caches the icon | Check that the `versionCode` went up before building |

## Next steps

[Building the APK](EN-Building-the-APK) · [Pairing and Devices](EN-Pairing-and-Devices) · [Phone App](EN-Phone-App) · [TV App](EN-TV-App)
