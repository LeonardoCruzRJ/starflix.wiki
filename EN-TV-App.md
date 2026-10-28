Versão em português: [App da TV](App-TV)

The TV app opens StarFlix with its own interface, made for the remote control: side menu, Home with highlights, libraries, search and a native player. This page shows how to install, connect and use the app on the TV.

## Before you begin

- The APK you built ([Building the APK](EN-Building-the-APK)) and a TV with **Android TV** or **Google TV**, with **Android 7.0** or newer
- The server on and on the **same network** as the TV, so it can find it on its own ([Server and Network](EN-Server-and-Network))
- For the **Play next** row on the TV launcher: **Android 8.0** or newer
- To connect through the phone: the [phone app](EN-Phone-App) already connected, by QR code or link

> [!NOTE]
> The same APK serves the phone and the TV. On a TV, the app opens the TV interface on its own, with no WebView and no touch screen.

## Install on the TV

Choose **one** of the ways.

### With adb

1. On the TV, turn on **USB/network debugging**.
2. On the computer, connect to adb, replacing `IP-DA-TV` with the TV's address:

```bash
adb connect IP-DA-TV:5555
```

3. Install the APK:

```bash
adb install -r starflix.apk
```

Expected output:

```text
Success
```

### By sideload

1. Copy `starflix.apk` to a USB drive, or send it with a file app or "Send Files to TV".
2. Open the file on the TV and allow installation from **unknown sources** when Android asks.

Once installed, **StarFlix** appears in the TV's app menu, with its own banner. To install a new version over the old one, see [Updating the App](EN-Updating-the-App).

## Connect the TV to the server

On first launch, the app shows the intro animation and starts looking for the server. The connection follows this path:

1. **The TV looks for the server on the network** (mDNS) for up to 8 seconds, with the message **Looking for your server…**.
2. **Found it:** the TV moves on to the account ([Connect the account with the code](#connect-the-account-with-the-code)).
   - If it finds **one** server, it uses it on its own after about 2 seconds.
   - If it finds **several**, it shows **Choose the server**, with the name and address of each. Choose with **OK**.
3. **Did not find it** (or you pressed **Back** during the search): the TV shows **Connect with phone** ([Connect with the phone](#connect-with-the-phone)).
4. If none of this works, **Enter address** is the last resort ([Enter the address](#enter-the-address)).

### Connect the account with the code

The **Connect this TV to your account** screen shows a **QR code**, a **6-character code** and the server's `/tv` address.

1. On the phone or the computer, read the QR code or open the address shown.
2. Sign in to StarFlix with your account and authorize the TV (if you open `/tv` without the QR, type the code).
3. The TV queries the server every 2 seconds and, once authorized, goes to the profile choice.

The code is valid for **10 minutes**; when it expires, the TV asks for another on its own. If there is an error, the **Try again** button starts over immediately. The details of authorization and revocation are in [Pairing and Devices](EN-Pairing-and-Devices).

### Connect with the phone

Without typing anything, the TV goes straight to the profiles:

1. On the TV, wait for the **Connect with phone** screen, with a QR code.
2. In the phone app, already connected, open **Settings → Connect a TV** and tap **Scan the TV's QR code**.
3. Point the camera at the TV's QR and confirm.

The phone and the TV must be on the **same network**. The QR is valid for **10 minutes**; after that, **Time expired. Generate a new QR code.** appears, with the **Generate new QR** button.

> [!NOTE]
> To connect a TV, the phone must have signed in to StarFlix by the website's **QR code or link**, not by username and password.

### Enter the address

1. On the **Connect with phone** screen, select **Enter address**.
2. Type the server address with the on-screen keyboard, such as `http://192.168.0.10:32000`.
3. Confirm. The TV shows the code screen and continues as in [Connect the account with the code](#connect-the-account-with-the-code).

## Choose the profile

The **Who's watching?** screen shows the account's profiles, with each one's picture or initial and color. Choose with **OK**.

- **Back** closes the app, without disconnecting the TV
- With no profiles, **No profiles. Create a profile on the website and try again.** appears ([Users, Profiles and Access](EN-Users-Profiles-and-Access))
- The TV remembers the chosen profile; on later launches it goes straight to Home

## Navigate

### Side menu

The menu sits on the left edge, collapsed into a pill of icons. Press **←** on the content to open it; **Back** closes it.

| Item | What it does |
|-|-|
| Avatar and profile name | Opens **Switch User** and **Disconnect TV** |
| **My Lists** | Opens the profile's My List (appears with the menu open) |
| **Search** | Opens search |
| **Home** | Goes back to Home |
| **Media libraries** | One entry for each pinned library the profile can see |

The library list updates on its own when a library is created, pinned or unpinned ([Libraries](EN-Libraries)).

### Home

Home has three tabs at the top, with the TV clock in the corner: press **↑** on the first row to reach them.

| Tab | Shows |
|-|-|
| **Recommended** | The profile's Home rows, such as **Continue watching** ([Customization](EN-Customization)) |
| **Explore** | One row per library, with the first 40 items |
| **Collections** | A **Collections in *library*** row for each library that has collections |

When focus rests on an item, the backdrop highlight shows the scenery, the logo, the synopsis and the rating. When you come back from another screen, focus returns to the last selected item. With no libraries, **Nothing here yet. Add a library on the website.** appears.

### Library

Each library has the **Recommended** and **Explore** tabs. On the **Explore** tab, the top bar has:

| Control | Function (each **OK** moves to the next option) |
|-|-|
| Filter | **All**, **Unwatched**, **Watched**, **In progress** |
| **Genres** | One genre at a time, or all |
| **by** | **Title**, **Year**, **Date Added**, **Last watched** |
| ⋮ | Reverses the sort direction |

The counter shows how many items pass the filter. With sorting by **Title**, an **alphabetical index** appears on the right edge; focusing a letter takes you to its first title. The grid loads more items as you get near the end.

The filter, the genre and the sort are stored **per profile** and also apply on the website.

### Search

1. Open **Search** in the side menu.
2. Type with the on-screen keyboard, or use **Space**, **Delete** and **Clear**.
3. If the TV has voice recognition, the **Dictate** button appears.

Results arrive as you type. With no result, **Nothing found for "text"** appears.

### My List

**My Lists** shows the movies and series the profile has added. To add or remove an item, use the **My List** button on the details page. An empty list shows **Your list is empty. Add items from the details page.**

### Details page

Opens when you choose a movie, a series, a season, an episode, a collection or a list. Depending on the item, it has:

- **Play** or **Continue** (when there is a saved position); on series, **Next: S1 · E2** indicates the following episode
- **From the beginning**, which ignores the saved position
- **My List**, to add or remove (on a series, the whole series)
- **Mark as watched** or **Mark as unwatched**
- Seasons and episodes, with the progress bar and the watched badge
- **Cast & Crew**, **Reviews & Analysis** (with **See all**) and **Related**

**Back** returns to the previous screen. On a movie or series opened from a library, the side menu highlights the matching library.

## Remote control

| Key | Navigation screens | Player |
|-|-|-|
| **OK** | Selects | Pauses or resumes (outside the controls); applies or opens the focused item |
| **←** **→** | Moves focus; **←** opens the menu at the edge | Goes back or forward **10 s** (holding, **30 s**) |
| **↑** | Goes up; at the top of Home, goes to the tabs | Shows the **Subtitles** and **Settings** icons |
| **↓** | Goes down | Shows the time bar |
| **Back** | Previous screen; on Home and on the profile choice, closes the app | Leaves the current state (icons or bar) before closing |

The player also responds to the remote's media keys: **Play/Pause**, **Play**, **Pause**, **Rewind** and **Fast-forward** (30 s) and **Stop** (closes the player). See [Shortcuts and Remote Control](EN-Shortcuts-and-Remote-Control).

## Play

When you choose **Play**, the app opens the native player:

- **Resumes** from the profile's saved position and moves on to the next episode when it ends, according to the profile's preference
- On the icon row (**↑**), **OK** on **Subtitles** opens the subtitle choice
- On the time bar (**↓**), the dot appears, **←** and **→** move it and **OK** applies; **↓** again opens the next episodes
- The **Skip intro** and **Next episode** buttons appear at the right time; **OK** triggers whichever is visible ([Skip Intro and Credits](EN-Skip-Intro-and-Credits))
- The position is saved on the server and applies to the phone and the website

Details in [Playback](EN-Playback) and [Subtitles](EN-Subtitles).

## Play next

**Continue watching** and the next episode of the series you watch appear in the **Play next** row on the TV home screen. **OK** opens the app and continues playback.

- The row shows up to **10 items**, from the most recent to the oldest, only from the chosen profile
- **Updates** when opening the app, when coming back from the player (the watched item leaves and the next one enters) and when choosing the profile
- **Clears** when switching profile, when disconnecting the TV, when the token is revoked and when the profile is deleted
- If you remove an item from the row through the launcher, the app does not publish it again until it leaves the server's list
- Works only on a TV with **Android 8.0** or newer. If the row does not appear, the TV may not grant the `WRITE_EPG_DATA` permission or may use another launcher; the app carries on normally

## After connecting

- The app stores the server, the TV token and the profile **encrypted**. On some TVs the Android keystore gets corrupted; in that case the app starts over from scratch and the TV only needs to be connected again
- Every 30 seconds the app checks whether the stored address answers. If the server's port or IP changed, it finds the same server through mDNS and restarts with the new address
- When returning from the background after more than 20 seconds, Home and the details reload (to reflect what you watched on another device)
- Token revoked: the TV goes back to the code screen. Profile deleted: it goes back to the profile choice. The server stays stored

## Switch profile and disconnect

In the side menu, open the avatar:

- **Switch User** goes back to the profile choice, without disconnecting the TV
- **Disconnect TV** notifies the server (the TV disappears from the list at `/tv`), deletes the token and takes it to the code screen

Users revoke their own TVs at `/tv` and the administrator revokes everyone's in the panel ([Pairing and Devices](EN-Pairing-and-Devices)).

## Verification

- [ ] **StarFlix** appears in the TV's app menu
- [ ] The TV finds the server, or shows **Connect with phone**
- [ ] After connecting, **Who's watching?** appears
- [ ] Home shows the rows and the backdrop highlight
- [ ] A movie opens in the player and **OK** pauses and resumes
- [ ] The TV appears in the device list at `/tv`

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| Goes straight to **Connect with phone** | TV and server on different networks, or the router blocks mDNS | Connect through the phone or type the address ([Server and Network](EN-Server-and-Network)) |
| **The TV has no Wi-Fi or Ethernet. Connect it to a network and try again.** | The TV has no local network address | Connect the TV to the network and use **Try again** |
| **Time expired. Generate a new QR code.** | The QR is valid for 10 minutes | Use **Generate new QR** |
| On the phone: **This is not a StarFlix TV QR code.** | The QR read is not the one on the **Connect with phone** screen | Read the QR on that screen, not the one on the code screen |
| On the phone: **To connect a TV, this phone must have signed in using the website’s QR code or link.** | The phone signed in with username and password | Reconnect the phone by QR or link ([Phone App](EN-Phone-App)) |
| On the phone: **Couldn’t reach the TV: phone and TV must be on the same Wi-Fi.** | Different networks | Put both on the same network |
| **Too many requests. Wait a few minutes.** | Code limit per IP (10 every 10 minutes) | Wait; behind a proxy, the limit applies to everyone together ([Server and Network](EN-Server-and-Network)) |
| **Server unreachable.** | The TV cannot reach the server | Check that the server is on and use **Try again** |
| The side menu does not open | It only reacts to **←** pressed on the content | Press **←** at the left edge |
| **"Title" has no video to play.** | The item has no video file | Check the library ([Libraries](EN-Libraries)) |
| **Item unavailable.** | The item was removed or the profile has no access | Go back and refresh Home |
| The TV went back to the code screen on its own | The TV was revoked at `/tv` or in the panel | Connect again |
| **Play next** does not appear | Android below 8.0, the TV does not grant `WRITE_EPG_DATA` or uses another launcher | See [Play next](#play-next) |

## Next steps

[Pairing and Devices](EN-Pairing-and-Devices) · [Updating the App](EN-Updating-the-App) · [Shortcuts and Remote Control](EN-Shortcuts-and-Remote-Control) · [Playback](EN-Playback)
