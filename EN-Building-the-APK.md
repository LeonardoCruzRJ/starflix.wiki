Versão em português: [Gerar o APK](Gerar-o-APK)

StarFlix does not ship a ready-made APK: you build your own with a single script, `scripts/build_apk.sh`, which also creates the signing key the first time.

## Before you begin

- A **Linux** machine with internet access. It can be the server itself or another computer: the StarFlix server does **not** need a JDK or the Android SDK
- The downloaded project (the `android/` folder and `scripts/build_apk.sh`), for example from the server installation ([Installation](EN-Installation))
- **JDK 17**
- **Android SDK** with platform 34 (`compileSdk 34`)
- About **2 GB of free memory** for Gradle (the project reserves 2 GB)

> [!NOTE]
> On the first build, Gradle downloads itself (version 8.7) and the app's dependencies (Google and Maven Central). After that, the cache is reused and later builds are much faster.

## 1. Install the JDK 17

```bash
sudo apt install -y openjdk-17-jdk unzip
```

Check the version:

```bash
java -version
```

The output should show version `17`.

## 2. Install the Android SDK

1. Download the **Command line tools** package (command line only, no Android Studio) from https://developer.android.com/studio#command-line-tools-only.
2. Unzip it so that `sdkmanager` ends up in `~/android-sdk/cmdline-tools/latest/bin/`:

```bash
mkdir -p ~/android-sdk/cmdline-tools
```

```bash
unzip commandlinetools-linux-*_latest.zip -d ~/android-sdk/cmdline-tools
```

```bash
mv ~/android-sdk/cmdline-tools/cmdline-tools ~/android-sdk/cmdline-tools/latest
```

3. Point `ANDROID_HOME` to the SDK:

```bash
export ANDROID_HOME=~/android-sdk
```

4. Accept the licenses and install the components:

```bash
yes | ~/android-sdk/cmdline-tools/latest/bin/sdkmanager --licenses
```

```bash
~/android-sdk/cmdline-tools/latest/bin/sdkmanager "platforms;android-34" "build-tools;34.0.0" "platform-tools"
```

`platform-tools` brings `adb`, used to install on the TV ([TV App](EN-TV-App)).

> [!TIP]
> Instead of the `ANDROID_HOME` variable, you can create the file `android/local.properties` with the line `sdk.dir=/path/to/android-sdk`. The script accepts both ways. The file does not go to Git.

## 3. Build

At the project root (the folder that contains `android/` and `scripts/`):

```bash
./scripts/build_apk.sh
```

The script:

| Step | What it does |
|-|-|
| 1 | Enters the `android/` folder |
| 2 | If `keystore.properties` **does not exist**, creates the `starflix.jks` key with a random password and writes the details to `keystore.properties` |
| 3 | Runs `./gradlew assembleRelease` |
| 4 | Copies the result to the project root as **`starflix.apk`** |

When it finishes, it shows the path:

```
APK: /caminho/do/projeto/starflix.apk
```

## The signing key

Every Android APK needs a signature. The script generates a 2048-bit RSA key, alias `starflix`, valid for 10,000 days.

| File | What for |
|-|-|
| `android/starflix.jks` | The key (keystore) |
| `android/keystore.properties` | Key path, alias and passwords |

> [!IMPORTANT]
> **Keep both files** in a safe place, outside the server. For Android to install a new version **over** the old one, it must be signed with the **same key**. Without the key, the new version can only be installed by uninstalling the previous one ([Updating the App](EN-Updating-the-App)).

> [!WARNING]
> Never publish `starflix.jks`, `keystore.properties` or `starflix.apk` in a repository or forum. The project's `.gitignore` already excludes them; do not force their inclusion.

To generate **a new key** (for example, after losing the old one), delete both files and run the script again. The new app will require uninstalling the old one.

## Verification

Check that the file exists:

```bash
ls -lh starflix.apk
```

See the certificate that signed the APK:

```bash
keytool -printcert -jarfile starflix.apk
```

The output should show `CN=StarFlix` as the certificate owner.

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `SDK location not found` | Neither `ANDROID_HOME` nor `android/local.properties` points to the SDK | Export `ANDROID_HOME` or create `local.properties` with `sdk.dir` |
| `Failed to install the following Android SDK packages as some licences have not been accepted` | Licenses not accepted | Run the `sdkmanager --licenses` from step 2 |
| `Permission denied` on `./gradlew` | The file lost its execute permission | `chmod +x android/gradlew` |
| Java version error | Gradle is using another JDK | Install JDK 17 and check `java -version` and `JAVA_HOME` |
| Failure to download Gradle or dependencies | No internet, proxy or firewall | Allow access to `services.gradle.org`, `dl.google.com` and `repo.maven.apache.org` |
| `Java heap space` or a build that dies | Low memory | Close other programs or use a machine with more memory |
| `Keystore file ... not found` | `keystore.properties` exists, but `starflix.jks` is gone | Restore the `.jks` from backup or delete both files to generate a new key |
| `build_apk.sh: Permission denied` | The script lost its execute permission | `chmod +x scripts/build_apk.sh` |

If the build fails for another reason, open an *issue* in the [repository](https://github.com/LeonardoCruzRJ/starflix/issues) with the final part of the error. **Never paste the passwords from `keystore.properties`.**

## Next steps

[Phone App](EN-Phone-App) · [TV App](EN-TV-App) · [Updating the App](EN-Updating-the-App) · [Android Apps](EN-Android-Apps)
