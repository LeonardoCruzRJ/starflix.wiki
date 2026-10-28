Versão em português: [Changelog](Changelog)

History of StarFlix changes from V665 to V697 (1.0.697), newest first.

## Before you begin

- The repository history starts at **V665**; earlier steps are in the TODO of `create.md`
- Each delivery bumps the version by one unit; server and app share the number ([Development](EN-Development))
- The app does not warn you that a new version exists: compare yours with this page ([Updating](EN-Updating), [Updating the App](EN-Updating-the-App))

> [!NOTE]
> Some repository messages record several versions together (for example, V693 to V696). The ranges marked *in history order* were deduced from the sequence of *commits*, without an exact number per change.

## How to see your version

```bash
curl -s http://localhost:32000/api/server-info
```

The `version` field holds the server number ([API](EN-API)). Adjust the port if you changed it in Settings → Server. In the app, the `versionName` is the same number.

To see the full history on the installed server:

```bash
git -C /data/starflix log --format='%ad %s' --date=short
```

## 1.0.697

- **Fix:** in *Other Videos* libraries, the player's Stop button returns to the library (before, it opened a nonexistent page) and *Remove from Continue Watching* and *Mark as watched* now work
- **Installer:** `install.sh` keeps the `imagens/` folder (the README figures) off the machine ([Installation](EN-Installation))

## 1.0.693 to 1.0.696

- **Profiles:** delete a profile with the trash can on the *Manage Profiles* screen, with the same confirmation as editing
- The **key profile** (the first profile created in the account) is never deleted
- Signed in to a family profile, the trash can appears only on that profile itself; signed in to the key profile, it appears on all of them
- Deletion exists only on the web: in the phone app and on the TV the route returns 403 ([Users, Profiles and Access](EN-Users-Profiles-and-Access))

## 1.0.688 to 1.0.692 (in history order)

- **Site:** header icons and logo readable on a light background, with the bar transparent over the artwork; CSS only

## 1.0.686 and 1.0.687

- **Backup:** **Restore** button on each backup, in Dashboard → Backup, without stopping the service by hand
- Before restoring, the server makes a copy of the current database and a new zip; if any step fails, it goes back to the previous state
- `/health` now also returns the `boot` field
- Waiting screen during the restore ([Backup and Restore](EN-Backup-and-Restore))

## 1.0.683 to 1.0.685 (in history order)

- **Android:** fixes the APK build (nested comment in `Txt.kt`) and removes the Kotlin warnings ([Building the APK](EN-Building-the-APK))
- **Continue watching:** syncs between site, phone and TV; progress is per profile, so the devices need to be on the same profile
- The player also saves when pausing, and the screens wait 1.5 s before reloading when coming back from the player
- The *Continue watching* row is rebuilt when you return to the tab or to the app

## 1.0.680 to 1.0.682

- **Server:** the **port** becomes configurable in Settings → Server (default 32000, from 1024 to 65535)
- The phone finds the server again through mDNS, by the same `id`, when no saved address answers after the port change ([Server and Network](EN-Server-and-Network), [Pairing and Devices](EN-Pairing-and-Devices))
- The server's default language no longer exists: the site uses the language chosen by the user ([Languages](EN-Languages))

## 1.0.676 to 1.0.679 (in history order)

- **Metadata:** data from previous languages is no longer discarded; it is kept and the item records the language it was saved in ([Metadata Agents](EN-Metadata-Agents))

## 1.0.674 and 1.0.675

- **Metadata:** the language of the agents (TMDB, TheTVDB and SubDL) becomes the user's, through the map of the 10 languages
- The language selector leaves the Agents screen and the libraries

## 1.0.665 to 1.0.673 (in history order)

- **Pairing:** fixes the 500 error in TV and phone pairing
- **App:** dates, durations and the decimal separator follow the device's language
- **App:** the phone and TV texts are translated into the 10 languages
- **App:** the app's language always follows the device's; the site's language remains independent ([Translating StarFlix](EN-Translating-StarFlix))

## Verification

1. The `version` in `/api/server-info` matches the last entry you expect
2. The app's `versionName` matches the server's

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| The server version did not change after updating | The service did not restart or the update failed | `sudo systemctl restart starflix` and check [Updating](EN-Updating) |
| The app and the server have different numbers | Only one of the two was updated | [Updating the App](EN-Updating-the-App) |
| I cannot find an old change | The history starts at V665 | See the steps in the project's `create.md` |

## Next steps

- [Updating](EN-Updating)
- [Roadmap](EN-Roadmap)
- [Contributing](EN-Contributing)
