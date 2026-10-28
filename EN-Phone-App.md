Versão em português: [App do Celular](App-Celular)

The phone app opens StarFlix full screen, with the same website, the same account and the same profiles as the browser, and plays videos in the app's own player. This page shows how to install, connect and manage the phone.

## Before you begin

- The APK you built ([Building the APK](EN-Building-the-APK)) and a phone with **Android 7.0** or newer
- The server on and reachable from the phone ([Server and Network](EN-Server-and-Network))
- To connect **away from home**: the **External address** set in **Settings → Server**
- For the QR code: the Python package `segno` on the server (it is in `requirements.txt` and installed by the installer)

## Install

1. Take `starflix.apk` to the phone (USB cable, message, cloud or another way).
2. Open the file. The first time, Android asks you to allow installing unknown apps **for the app you used to open the APK** (file manager, browser, etc.): allow it.
3. Confirm the installation and open **StarFlix**.

To install a new version over the old one, see [Updating the App](EN-Updating-the-App).

## Connect to the server

On first launch, the app shows **Welcome to StarFlix** and looks for the server on the network for about 5 seconds. Choose **one** of the ways:

| Method | Signs in with | Best for |
|-|-|-|
| [Local network](#over-the-local-network) | Username and password | Phone on the same network as the server |
| [QR code](#by-qr-code) | The account that generated the QR, with no password typed | Connecting quickly, at home or away |
| [Link](#by-link) | The account that generated the link, with no password typed | Those who cannot read the QR (for example, the QR is on the phone itself) |
| [Address](#by-address) | Username and password | Last resort |

In all of them, the app shows **Connect to *server name* (address)?** before connecting. Check the name and tap to confirm.

### Over the local network

1. Wait for **Server found: *name***.
2. Tap it and confirm.
3. Sign in with **username and password** on the login screen and choose the profile.

If **No server found on the network.** appears, use one of the other ways.

### By QR code

1. On the website, on a computer or another device, open the profile menu and click **Connect Phone**.
2. In the app, tap **Scan QR code** and allow camera use (it is only requested here).
3. Point the camera at the QR on the screen and confirm.

The QR is valid for **60 seconds** and **only once**; the page renews it on its own. A photo of the screen does not work.

> [!NOTE]
> If the server address is a local network one (`192.168.x.x`, `.local`), the QR only works with the phone **on the same network**. To connect from outside, set the **External address** ([Server and Network](EN-Server-and-Network)).

### By link

1. On the website, in **Connect Phone**, open **No camera? Use a link** and click **Generate single-use link**.
2. Open the link on the phone. The page shows **Open in the StarFlix app**; tap it.
3. Or, in the app, tap **Use link or address**, paste the link into **Use link** and confirm.

The link is valid for **24 hours** and only once.

> [!WARNING]
> Whoever opens the link first signs in to StarFlix **as you**. Send it only to yourself and do not publish it.

### By address

1. Tap **Use link or address**.
2. Type the server address, such as `192.168.0.10:32000` or `https://seu-dominio`.
3. Confirm and sign in with username and password.

## After connecting

- The app stores the server and the **device token** encrypted. Whoever connected by QR or link does not need to type a password again, and the session is rebuilt on its own if it drops
- On launch, the app tests all known server addresses at the same time and uses the first one that answers. If the IP or the port changed, it looks for the server on the network and updates the address
- If no address answers, an error screen appears with **Try again**; it also re-evaluates the addresses when the network changes
- Links to other websites open in the phone's browser, not inside the app

## Play

When you tap **Play**, the app opens the native player, always in landscape:

- **Resumes** from where the profile stopped and saves the position every 10 seconds
- Plays the file **directly** when the phone can decode it; if not, the server converts it. On failure, the app tries again the other way
- Choice of **quality** (Original or the server's qualities), **audio track** and **subtitle**, including subtitle search on SubDL
- **Skip intro** and **Next episode** (according to the profile's preferences) and switching to the previous and next episode
- **Picture-in-Picture** (floating window)

Details in [Playback](EN-Playback) and [Subtitles](EN-Subtitles).

## Profile pictures

When you change a profile's picture, the website asks for an image: the app offers the **gallery**, files or the **camera**.

## Connect a TV from the phone

With the app connected, **Settings → Connect a TV → Scan the TV's QR code** authorizes a TV without typing anything ([Pairing and Devices](EN-Pairing-and-Devices)).

## Manage connected phones

On the website, in **Connect Phone**, the **Connected phones** list shows the device name and the connection date. **Revoke** disconnects the device, which goes back to the connection screen. The administrator sees and revokes the phones of **all** users in the same list.

## Verification

- [ ] The app shows **Server found** or accepts the QR, the link or the address
- [ ] After connecting, the StarFlix Home appears, with the chosen profile
- [ ] A movie opens in the app's player, in landscape
- [ ] The phone appears in **Connect Phone → Connected phones**

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **No server found on the network.** | Different networks, or the router blocks mDNS | Connect by QR, link or address; check **Announce the server on the local network (mDNS)** in **Server** |
| **StarFlix server not found at this address.** | Wrong address, port or protocol | Check `http://IP:port` in the phone's browser |
| **This QR or link has already been used or has expired** | The QR is valid for 60 s and the link for 24 h, both once | Generate another in **Connect Phone** |
| **Invalid link or QR code.** | Incomplete link or of another kind | Generate it again and copy it whole |
| **This device was disconnected from the server.** | The phone was revoked, or the token was deleted | Connect again by QR or link |
| QR does not appear on the website; only the link | The `segno` package is not installed | `sudo python3 -m pip install --break-system-packages segno` and restart the service |
| **Too many attempts. Wait a few minutes.** | 10 invalid QR or link attempts from the same IP in 10 minutes | Wait; behind a proxy, the limit applies to everyone together ([Server and Network](EN-Server-and-Network)) |
| The QR is not read | Camera denied to the app | Allow the camera in the app's permissions on Android |
| The website does not let you read the QR on the phone itself | The QR needs **another** device | Generate a single-use link and open it on the phone |

## Next steps

[TV App](EN-TV-App) · [Pairing and Devices](EN-Pairing-and-Devices) · [Playback](EN-Playback) · [Updating the App](EN-Updating-the-App)
