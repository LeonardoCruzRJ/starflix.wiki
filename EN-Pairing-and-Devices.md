Versão em português: [Pareamento e Aparelhos](Pareamento-e-Aparelhos)

Pairing is the process that authorizes a phone or a TV to sign in to StarFlix with your account, without typing a password on the device. This page explains how each method works, how to see and revoke connected devices, and what the **Devices** card on the Dashboard is for.

## Before you begin

- The server on and reachable from the device ([Server and Network](EN-Server-and-Network))
- The app installed on the phone or the TV ([Phone App](EN-Phone-App), [TV App](EN-TV-App))
- For the phone QR code: the Python package `segno` on the server (it is in `requirements.txt`)

## Overview

| Device | Method | Who generates it | Validity | Use |
|-|-|-|-|-|
| Phone | **QR code** | The website, in **Connect Phone** | 60 s | Once |
| Phone | **Link** | The website, in **Connect Phone** | 24 h | Once |
| TV | **6-character code** (or the TV's QR) | The TV | 10 min | Once |
| TV | **Connect with phone** (ticket) | The phone, already connected | 5 min | Once |

In every method, the server hands the device its **own token**, only once. The database stores **only the hash** of the token, never the token in plain text. Each phone and each TV has its own token, and that is what you revoke.

> [!NOTE]
> Without network discovery (mDNS), every method works by typing the server address. The app finds the server on its own through the `_starflix._tcp.local.` announcement, described in [Server and Network](EN-Server-and-Network).

## Connect a phone

On the website, open the profile menu and click **Connect Phone**. The page has:

1. **Scan QR code:** the app reads the QR in **Scan QR code from the website**. The code changes every few seconds and works only once: a photo of the screen does not work.
2. **No camera? Use a link:** **Generate single-use link** creates a link valid for 24 hours.
3. **Connected phones:** the list of devices already connected.

> [!WARNING]
> Whoever opens the link first signs in to StarFlix **as you**. Send it only to yourself.

If the QR appears with a note that the address only works on the same network, set the **External address** in **Settings → Server**. The step-by-step on the device is in [Phone App](EN-Phone-App).

Each user can generate up to 60 QR codes or links every 10 minutes.

## Connect a TV

### With the code

On the website, open the profile menu and click **Connect a TV**.

1. On the TV, open StarFlix. It shows a **6-character code** and a QR code.
2. On the **Authorize a TV** page, type the code and click **Authorize**.
3. The TV signs in within a few seconds and moves on to the profile choice.

Code details:

- It has 6 characters, without `0`, `O`, `1`, `I` and `L`, to avoid confusion
- It is valid for **10 minutes**; the TV asks for another on its own when it expires
- It works only once

**With the TV's QR:** when you read the QR on the TV screen with the phone, the browser opens `/tv?code=…` and authorizes **on its own**, if you are already signed in. A link coming from **another site** only fills in the code: you still need to click **Authorize**.

In the phone app, this same page has the **Scan the TV's QR code** button, used in [From the phone](#from-the-phone-without-typing-anything).

### From the phone (without typing anything)

For a TV that did not find the server. The phone must be connected to the server **by QR code or link**.

1. On the TV, open **Connect with phone**. It shows a QR with its address on the network.
2. In the phone app: **Settings → Connect a TV → Scan the TV's QR code**.
3. The phone asks the server for a single-use **ticket** (valid for 5 minutes) and hands it to the TV, on the local network.
4. The TV exchanges the ticket for a token and goes straight to the profile choice.

How this is protected:

- The TV opens a mini server on a random port **only while the screen is open**; it closes on completion, on exit or after 10 minutes
- The phone's request is only valid with the right 128-bit key; **3 wrong keys** generate a new key
- The phone app only accepts **local network** addresses (private IP) for the TV
- The ticket is single-use and the server stores it only as a hash

## Manage connected devices

| Where | Who sees it | What it shows |
|-|-|-|
| **Connect a TV** (`/tv`), **Connected TVs** section | Each user sees **their** TVs | Name, **Connected on** and **seen** |
| **Connect Phone** (`/phone`), **Connected phones** section | The user sees **their** phones; the administrator sees **everyone's** | Name, **Connected on** and **seen** |
| **Users** in the administration panel (`/admin/users`), **Connected TVs** | Only the administrator, the TVs of **everyone** | Name, username, dates |

The device name comes from the device itself (up to 40 characters): the TV sends its model; the phone sends the name given by the app, or **Phone** if empty. The **seen** date is updated at most once per minute.

### Revoke

Click **Revoke** next to the device and confirm.

- **TV:** the token stops working **immediately**; the TV goes back to the code screen
- **Phone:** the session drops on the next call; the app goes back to the connection screen
- To reconnect, repeat the pairing

The TV itself also disconnects with **Disconnect TV**, in the avatar menu ([TV App](EN-TV-App)), and disappears from the list.

> [!IMPORTANT]
> The device token only stops working when it is **revoked** or when the **user is deleted**. Changing the password or using **sign out of other devices** on the account does not disconnect TVs and phones: revoke them in the list.

## The Devices card (Dashboard)

The **Devices** card, on the administrator's Dashboard, is **not** the list of paired devices. It lists browsers, phones and TVs that **have already played something**, with what each one decodes, for example: `H.264, HEVC · AAC, AC3 · 10 bits · HDR · 6 canais`.

- The device enters the list when it plays a video; the Android app appears as **App Android** (a fixed name in the server code, not translated) and browsers as browser and system
- A TV is identified by its registration; the others, by user and browser
- The record is only rewritten, at most, once an hour when nothing changed
- **Must play without transcoding:** check the devices that cannot receive conversion. Items that those devices could only play with remux or transcode become candidates for [Optimized Versions](EN-Optimized-Versions). With no device checked, the candidate list stays empty
- **Delete device** removes the row; it comes back if the device plays again

## Verification

- [ ] After connecting, the TV appears in **Connected TVs** (`/tv`)
- [ ] After connecting, the phone appears in **Connected phones** (`/phone`)
- [ ] When you revoke a TV, it goes back to the code screen
- [ ] When you revoke a phone, the app goes back to the connection screen
- [ ] A device that played a video appears in the **Devices** card

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **Invalid or expired code. Check the code on the TV screen.** | The code expired (10 min), was already used or was typed wrong | Type the TV's current code |
| **Too many wrong attempts. Wait a few minutes.** | 10 wrong codes in 10 minutes from the same IP | Wait; behind a proxy, the limit applies to everyone together ([Server and Network](EN-Server-and-Network)) |
| The TV shows **Too many requests** | More than 10 codes requested in 10 minutes from the same IP | Wait a few minutes |
| **Ticket already used or expired. Try connecting again from the phone.** | The ticket is valid for 5 minutes and once | Read the TV's QR again |
| **Too many requests** when connecting a TV from the phone | More than 20 tickets in 10 minutes from the same phone | Wait a few minutes |
| The phone cannot connect the TV | The phone signed in with username and password, or is on another network | Reconnect the phone by QR or link; put both on the same network |
| **This QR or link has already been used or has expired** | The QR is valid for 60 s and the link for 24 h, both once | Generate another in **Connect Phone** |
| The phone QR does not appear, only the link | The `segno` package is not installed | `sudo python3 -m pip install --break-system-packages segno` and restart the service |
| **TV not found.** or **Phone not found.** when revoking | The device was already removed | Refresh the page |
| The **Devices** card is empty | No device has played anything yet | Play a video on the device |

## Next steps

[Updating the App](EN-Updating-the-App) · [TV App](EN-TV-App) · [Phone App](EN-Phone-App) · [Optimized Versions](EN-Optimized-Versions) · [Users, Profiles and Access](EN-Users-Profiles-and-Access)
