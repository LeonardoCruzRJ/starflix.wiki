Versão em português: [Solução de Problemas](Solução-de-Problemas)

This page gathers the most common StarFlix problems in the order you should investigate them: first confirm the server is up, then find the symptom in the right area. Each row gives the symptom, the likely cause and the fix, with a link to the page that explains the subject in full.

## Before you begin

- `sudo` access to the server, to read the service log ([Monitoring and Logs](EN-Monitoring-and-Logs))
- The installer's service is named `starflix` ([Installation](EN-Installation))
- An **administrator** account for the Dashboard in **Settings → Dashboard**

## Quick diagnosis

Follow the steps in order; stop at the first one that fails.

1. Check that the service is active:

```bash
sudo systemctl is-active starflix
```

Expected output:

```text
active
```

2. Check that the server responds (replace `32000` with the port saved in **Settings → Server**):

```bash
curl -s http://127.0.0.1:32000/health
```

Expected output (the value of `boot` changes on every start):

```text
{"boot":"a1b2c3d4e5f6","status":"ok"}
```

3. Read the last lines of the log:

```bash
sudo journalctl -u starflix -n 50
```

4. If the service does not start, look for the cause at the end of the log: `ValueError` means an invalid value in `scripts/.env` ([Configuration](EN-Configuration)); `Address already in use` means the port is taken ([Server and Network](EN-Server-and-Network)).

## Verification

The server is healthy when `systemctl is-active` answers `active`, `/health` returns `status: ok` and the `/login` page opens in the browser.

> [!TIP]
> When a page of the site shows **Something went wrong**, the server logged the error: look for `Erro não tratado em` in the journal, right before the traceback (the log text is written in Portuguese).

## Common problems

### Installation and updating

The installer prints its messages in Portuguese, so they are quoted exactly.

| Symptom | Cause | Fix |
|-|-|-|
| `Erro: execute como root (sudo).` | The installer ran without `sudo` | Run it with `sudo` ([Installation](EN-Installation)) |
| `Erro: este instalador suporta Debian/Ubuntu (apt).` or `Erro: systemd não encontrado.` | Another distribution, or a system without systemd | Use the [Manual Installation](EN-Manual-Installation) |
| `Erro: o serviço não respondeu.` | The service did not start within 30 s | `journalctl -u starflix -n 50` and follow the diagnosis above |
| The installer stops at `git pull` | Project files were changed by hand | See [Updating](EN-Updating#locally-modified-files) |
| Broken interface after updating | Old browser cache | Reload with `Ctrl+Shift+R` |
| `error: externally-managed-environment` | `pip` refuses to install into the system Python | Use `--break-system-packages` ([Manual Installation](EN-Manual-Installation)) |

### Access and sign-in

| Symptom | Cause | Fix |
|-|-|-|
| The first-access screen (`/setup`) appears on a server that already had users | The database is empty: `STARFLIX_DATA` points to another folder, or the restore did not happen | Stop the service and fix the folder ([Configuration](EN-Configuration)) or restore the backup ([Backup and Restore](EN-Backup-and-Restore)) |
| **Invalid username or password.** | Wrong data typed | Type it again; an administrator can reset the password ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |
| **Too many attempts. Wait a few minutes.** | 5 errors in a row block the IP for 5 minutes | Wait. Behind a proxy, the block applies to everyone together ([Security](EN-Security)) |
| **Session expired. Please sign in again.** | The session expired (30 days) or the session key changed | Sign in again ([Configuration](EN-Configuration)) |
| **Access denied** | The account is not an administrator, or has no access to the library | Ask an administrator ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |
| **Page not found** on an item | The item was removed, or the profile lost access | Go back and refresh Home |

### Libraries and metadata

| Symptom | Cause | Fix |
|-|-|-|
| Empty library after the scan | Wrong folder, no read permission or names outside the pattern | [Libraries](EN-Libraries) and [File Naming](EN-File-Naming) |
| Items with only the file name, no cover | Missing or invalid TMDB key | Add it in **Settings → Agents** ([Metadata Agents](EN-Metadata-Agents)) |
| Movie with another movie's cover or title | Ambiguous name or no year | Include the year and use **Fix Match…** |
| Episode does not appear | Name without `SxxEyy` | Rename it ([File Naming](EN-File-Naming)) |
| Items disappeared after a scan | Files deleted, moved or disk unmounted | Mount the disk and scan again |
| Metadata in the wrong language | The metadata language belongs to the server, and the last change wins | See [Languages](EN-Languages) |

### Playback

| Symptom | Cause | Fix |
|-|-|-|
| **ffmpeg is not installed** | `ffmpeg` is not in the service's `PATH` | `sudo apt install -y ffmpeg` and restart the service ([Requirements](EN-Requirements)) |
| **Failed to start transcoding** | `ffmpeg` refused the command (for example, an old version) or did not produce the first segment within 90 s | See the `[stream] falha ao iniciar …` line in the journal ([Playback](EN-Playback)) |
| **Server busy: simultaneous transcode limit reached** | `STARFLIX_MAX_TRANSCODES` is full | Raise the limit or prefer direct play ([Performance and Tuning](EN-Performance-and-Tuning)) |
| **Not enough disk space to transcode** | Less than `STARFLIX_MIN_FREE_GB` free in `data/transcode` | Free up space or lower the limit |
| **File has no video** | The file has only audio, or the analysis found no video track | Check the file and scan the library |
| Video takes long to start in 4K HDR | Heavy conversion on the CPU | Lower the **Maximum height when converting** or generate an [optimized version](EN-Optimized-Versions) |
| Washed-out colors in HDR | `ffmpeg` has neither `tonemapx` nor `zscale`+`tonemap` | See [Playback](EN-Playback#hdr-and-dolby-vision) |
| The subtitle does not appear | Name outside the pattern, or an image track (PGS, VobSub) | See [Subtitles](EN-Subtitles) |
| The **Skip intro** button does not appear | No marker detected, or `fpcalc` is missing | See [Skip Intro and Credits](EN-Skip-Intro-and-Credits) |

### Network and Android apps

| Symptom | Cause | Fix |
|-|-|-|
| The page does not open from another computer | Firewall or a different port | Open the port and check with `ss -ltnp \| grep 32000` ([Server and Network](EN-Server-and-Network)) |
| The app does not find the server | Another network, or the router blocks mDNS | Connect by QR, link or address ([Android Apps](EN-Android-Apps)) |
| **This QR or link has already been used or has expired.** | The QR and the link work once and expire | Generate another in **Connect Phone** ([Pairing and Devices](EN-Pairing-and-Devices)) |
| **Invalid or expired code. Check the code on the TV screen.** | The TV code is valid for 10 minutes and works once | Type the current code |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` when updating the app | APK signed with another key | Use the original `starflix.jks` ([Updating the App](EN-Updating-the-App)) |
| The APK does not build | Missing SDK, licenses or JDK | See [Building the APK](EN-Building-the-APK) |

### Backup and migration

| Symptom | Cause | Fix |
|-|-|-|
| **The file is not a valid zip.** or **The backup does not contain the database (starflix.db).** | Wrong file or incomplete download | Use a backup generated by the Dashboard ([Backup and Restore](EN-Backup-and-Restore)) |
| Blank covers after restoring | `data/posters/` is not part of the backup | See [Backup and Restore](EN-Backup-and-Restore#restoring-without-the-covers) |
| Items appear but do not play on the new server | The video path changed | Mount at the same path ([Moving to Another Server](EN-Moving-to-Another-Server)) |

### Performance and disk

| Symptom | Cause | Fix |
|-|-|-|
| All playbacks stutter together | More transcodes than the CPU can handle | [Performance and Tuning](EN-Performance-and-Tuning) |
| `data/transcode` or `data/trickplay` grow without stopping | Cleanup turned off, or many thumbnails | See [Performance and Tuning](EN-Performance-and-Tuning) and [Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails) |
| The server gets slow during the scan | Large library on a NAS | Raise `STARFLIX_SCAN_INTERVAL` or scan at a quiet time |

## If nothing works

Open an *issue* in the [repository](https://github.com/LeonardoCruzRJ/starflix/issues) with the StarFlix version, the log excerpt and what you already tried.

> [!WARNING]
> Before pasting any excerpt, remove passwords, API keys and the contents of `scripts/.env`.

## Next steps

- [FAQ](EN-FAQ)
- [Monitoring and Logs](EN-Monitoring-and-Logs)
- [Performance and Tuning](EN-Performance-and-Tuning)
