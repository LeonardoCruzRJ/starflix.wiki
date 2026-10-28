Versão em português: [App Android](App-Android)

StarFlix has **a single Android app** (`com.starflix.app`) that works on the **phone** and on the **TV** (Android TV and Google TV). This page shows how it works; each step has its own page.

## Overview

| | Phone | TV |
|-|-|-|
| **Interface** | The StarFlix website inside the app (WebView) | Native interface made for the TV, no touch |
| **Playback** | The app's native player (ExoPlayer, with HLS) | The app's native player |
| **Control** | Touch | Remote control D-pad |
| **Connection** | Local network (mDNS), QR code, link or typed address | Local network (mDNS), QR code through the phone or typed address |
| **Extras** | Camera to read the connection QR and profile pictures | **Play next** row on the home screen |

The app decides on its own: if the device is in TV mode, it opens the TV interface; otherwise, it opens the phone one.

## Requirements

- A working StarFlix server reachable from the device ([Installation](EN-Installation))
- Phone with **Android 7.0** or newer; TV with Android TV or Google TV
- The app speaks **HTTP** with the server (it accepts `http://IP:port`). For access over the internet, use the external address ([Server and Network](EN-Server-and-Network))
- To build the APK: JDK 17 and the Android SDK ([Building the APK](EN-Building-the-APK))

## Get the app

StarFlix **does not distribute a ready-made APK**: you build your own with `scripts/build_apk.sh`, which signs the app with **your** key. Then install `starflix.apk` on the phone or TV.

> [!IMPORTANT]
> Keep `android/starflix.jks` and `android/keystore.properties`. Without the same key, a new version of the app does not update the installed one: you would have to uninstall first ([Updating the App](EN-Updating-the-App)).

The app version follows the server's: server `1.0.697` and app `versionName 1.0.697` (`versionCode 697`).

## How the app finds the server

The app **has no fixed address**. The first connection can be made in four ways:

| Method | How it works | When to use |
|-|-|-|
| **Local network (mDNS)** | The app looks for the `_starflix._tcp` announcement on the network and shows **Server found** | Device on the same network as the server |
| **QR code** | On the website, **Connect Phone** shows a QR code that the app reads. On the TV, the QR can be read by the phone that is already connected, in **Connect a TV** | No mDNS, or to connect without typing |
| **Link** | `starflix://connect?...`, pasted or opened on the phone | Connection sent by message |
| **Address** | `http://IP:32000` typed in | Last resort |

The app always asks for **confirmation** before connecting. After that:

- The server, the name and the device token are stored **encrypted** on the device
- The app stores the external address and the local addresses, tests them all at the same time and uses the first one that answers **with the same server identifier**
- If nobody answers (the port or the IP changed), the app looks up the server with the same identifier through mDNS and saves the new address
- The app learns new server addresses on every connection (for example, a domain change)

Details in [Pairing and Devices](EN-Pairing-and-Devices).

## Permissions

| Permission | What for |
|-|-|
| Internet | Talking to the server |
| Camera | **Only** in the QR reader on the connection screen (and profile pictures from the phone); optional |
| `WRITE_EPG_DATA` | Publishing the **Play next** row on the TV launcher |

The app does not use Android cloud backup (`allowBackup` is off).

## Phone

Opens the StarFlix website with the same account and the same profiles as the browser. Playback uses the app's player, and the highlight at the top of Home shows the items of the first row ([Customization](EN-Customization)). See [Phone App](EN-Phone-App).

## TV

Its own interface for a remote control, with the same profiles and the libraries granted to the account. On the Android TV home screen, the **Play next** row shows what you were watching and the next episode of series. See [TV App](EN-TV-App).

## Language

The app's texts exist in the 10 StarFlix languages and follow the Android language; from Android 13 you can choose the language for the app only ([Languages](EN-Languages)).

> [!NOTE]
> The website's logo and intro animation ([Customization](EN-Customization)) do **not** appear in the Android app.

## Verification

- [ ] The app opens and shows **Server found** or the connection screen
- [ ] After connecting, the phone opens the website; the TV shows the profile choice
- [ ] Playing a movie opens the app's player

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| The app does not find the server | Device on another network, or mDNS blocked on the router | Use QR, link or address ([Server and Network](EN-Server-and-Network)) |
| "This QR or link has already been used or has expired" | The QR and the link work once and expire | Generate another in **Connect Phone**, on the website |
| Error screen when opening the app | No known address answered | Tap **Try again**; check that the server is on |
| The app update does not install | APK signed with another key | Use the same `starflix.jks` or uninstall first |
| **Play next** does not appear | Android below 8.0, the TV does not grant `WRITE_EPG_DATA` or uses another launcher | See [TV App](EN-TV-App) |

## Next steps

[Building the APK](EN-Building-the-APK) · [Phone App](EN-Phone-App) · [TV App](EN-TV-App) · [Pairing and Devices](EN-Pairing-and-Devices) · [Updating the App](EN-Updating-the-App)
