Versão em português: [Backup e Restauração](Backup-e-Restauração)

StarFlix keeps a copy of the **database** and the **profile photos** in a `.zip`, automatically every 7 days, and restores any of them from the site or from the command line. This page explains what is included and what is left out, how to set it up, how to restore and how to protect yourself from a restore that goes wrong.

## Before you begin

- An **administrator** account for everything done on the site (**Settings → Dashboard**)
- Free space in `data/backups` for the `.zip` files (the size depends only on the database and the photos, not on the videos)
- To restore from the command line, `sudo` access to the server ([Installation](EN-Installation))

## What goes into the backup

| Included | Where it is on the server | What it contains |
|-|-|-|
| `starflix.db` | `data/starflix.db` | Users, profiles, libraries, items, progress, My List, ratings, collections and lists, **API keys**, site settings and TV and phone **pairings** |
| `avatars/` | `data/avatars/` | Profile photos |

## What is **not** included

| Left out | Where it is | Result after restoring |
|-|-|-|
| Videos | The library folders | They are never part of the backup. Copy them separately |
| Covers, backgrounds, logos, cast photos and images you uploaded | `data/posters/` | They appear blank, with the title, until they are downloaded again ([below](#restoring-without-the-covers)) |
| Custom logo and intro animation | `data/branding/` | They go back to the default until you upload them again ([Customization](EN-Customization)) |
| Optimized versions | `data/optimized/` | They are generated again ([Optimized Versions](EN-Optimized-Versions)) |
| Seek bar thumbnails | `data/trickplay/` | They come back with **Generate thumbnails** ([Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails)) |
| Cached transcode sessions and converted subtitles (`.vtt`) | `data/transcode/`, `data/subs/` | They are rebuilt as you watch |
| Login cookie key | `data/secret.key` | On a new server, everyone signs in again (paired TVs and phones keep working, because the pairing is in the database) |
| Environment variables | `scripts/.env` | Copy the file separately ([Configuration](EN-Configuration)) |

> [!WARNING]
> The backup contains the **API keys** (TMDB, TheTVDB, OMDb, SubDL). StarFlix writes the `.zip` with permission `600` (only the owner can read it). Keep the copies you download in a safe place and do not publish them ([Security](EN-Security)).

## Automatic backup

The server checks **every hour** (and at startup) whether too many days have passed since the last backup:

| Situation | What happens |
|-|-|
| **7 days** (default) have passed since the last one | It makes a backup |
| The server was off and the deadline passed | It makes a backup right after starting |
| There has never been a backup | It makes one at the next check (within 1 hour) |
| A library scan is in progress | It **postpones** and tries again at the next check |
| The backup fails | The reason goes to the log and the next check tries again |

- The backup is made **without stopping the server**: StarFlix takes a consistent copy of the database and checks its integrity before packing it. If the check fails, the backup is discarded
- The file is named `starflix-AAAAMMDD-HHMMSS.zip`, in `data/backups/`
- When the number of backups to keep is exceeded, the **oldest** ones are deleted

> [!NOTE]
> The hourly check is part of the same periodic loop of the server. With `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`, that loop stops and the automatic backup stops **as well** ([Configuration](EN-Configuration)).

## Set up and back up on the site

In **Settings → Dashboard**, on the **Backup** card:

| Control | Effect |
|-|-|
| **Back up now** | Makes a backup in the background. With one already running: **A backup is already in progress.** |
| **Every** *N* **days (0 disables)** | Interval of the automatic backup. From **0** to **365**; **0** turns it off |
| **Keep** *N* | How many backups to keep. From **1** to **30**; default **4** |
| **Save** | Saves the two options. **Saved.** confirms |

The card text shows **Last:** (date and size) and **Next:** (expected date, **off** or **at the next check (within 1 h)**). Each backup in the list has **Restore**, **Download** and **Delete**.

> [!IMPORTANT]
> When you **lower** the **Keep** value and save, the backups beyond the limit are **deleted immediately**. Download the ones you want first.

Values outside the ranges show **Days: 0 to 365 (0 turns it off). Keep: 1 to 30.**

### Copy it off the server

A backup that stays only on the server is lost along with it. Download it with the **Download** button or copy it from the terminal:

```bash
scp usuario@servidor:/data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip .
```

## Restore from the site

1. In **Settings → Dashboard**, click **Restore** next to the backup
2. Read the warning and confirm with **Restore**: the server will restart and the current database and profile photos will be replaced
3. **Please wait, restoring backup…** appears; StarFlix checks the backup, restores it and comes back by itself
4. When the server is back, the page reloads

- The **Restore** button is disabled while a backup is in progress
- If the server takes more than **3 minutes**, **The server is taking a while to come back. Wait a moment and reload the page.** appears with the **Reload** button
- If the restore fails, the screen shows the reason on the backup card (see [Common problems](#common-problems))

> [!NOTE]
> Restoring from the site only works when the server was started by `run.py`, which is the case for the installer systemd service. In any other run mode you see **Restoring from the site only works when the server was started by run.py (service). Use the command line.**

## Restore from the command line

Use it when the site does not open, on a new server or for a `.zip` that is outside `data/backups/`.

1. Stop the service:

```bash
sudo systemctl stop starflix
```

2. Go to the installation folder:

```bash
cd /data/starflix
```

3. Restore (replace it with the path of your `.zip`):

```bash
sudo python3 scripts/restore_backup.py data/backups/starflix-AAAAMMDD-HHMMSS.zip
```

4. Start the service:

```bash
sudo systemctl start starflix
```

Expected output of step 3 (the script prints in Portuguese):

```
Restaurado: banco e 3 foto(s) de perfil.
Backup de segurança do estado anterior: /data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip
O banco anterior ficou em /data/starflix/data/starflix.db.antes-restore
Agora suba o servidor: sudo systemctl start starflix
```

- The script refuses to run with the server on: `o servidor parece estar ligado (porta … responde). Pare com: sudo systemctl stop starflix` (the message is in Portuguese; it means the server seems to be on, with its port answering). The `--force` argument skips this check; use it only when you are sure the server is stopped
- If you changed `STARFLIX_DATA`, export the variable first (the terminal command does **not** read `scripts/.env`): `export STARFLIX_DATA=/outra/pasta` ([Configuration](EN-Configuration))

## What StarFlix does to protect you

Before replacing any file, the restore:

1. **Checks** the `.zip`: it must be a valid, intact zip with `starflix.db` and, at most, files inside `avatars/`; the database goes through `integrity_check` and must have the users table
2. **Makes a safety backup of the current state**: a new `.zip` in `data/backups/` (it shows in the Dashboard list) and a copy of the database in `data/starflix.db.antes-restore`
3. **Prepares everything on the side**, without touching the current files, and only then swaps the database and the photos
4. **Checks the result**. If **any** step after the backup fails, it returns to the previous state by itself

| Stays on the server afterwards | What it is |
|-|-|
| `data/starflix.db.antes-restore` | The database from before the restore |
| `data/avatars.antes-restore/` | The photos from before the restore |
| A new `.zip` in `data/backups/` | The safety backup of the previous state |

> [!IMPORTANT]
> The safety backup is an ordinary backup and **enters the rotation**: over time, the new automatic backups push it past the **Keep** limit. If you want to keep it, download it. The `.antes-restore` files are **replaced** on the next restore.

What was done **after** the moment of the backup (playback progress, added items, settings) is gone from the restored database; only the safety backup keeps that state.

## Restoring without the covers

The backup does not carry `data/posters/`. To recover everything, choose one of these paths:

- **Copy the folder too**, before restoring, to the new server:

```bash
sudo cp -a /data/starflix/data/posters /novo/starflix/data/
```

- **Or download again:** in the library ⋮ menu, **Refresh All Info** matches the items again and downloads the images once more ([Libraries](EN-Libraries)). Images you uploaded by hand (collections, lists, edited items) need to be uploaded again

## Restoring from one version to another

- A backup from an **older** version can be restored on a newer installation: the server adjusts the database at startup
- A backup from a **newer** version on **older** code is not supported. Update the code first ([Updating](EN-Updating))

## Verification

- [ ] On the **Backup** card, the text shows **Last:** with a date and size
- [ ] `data/backups/starflix-AAAAMMDD-HHMMSS.zip` exists
- [ ] Downloading the `.zip` and opening it shows `starflix.db` and the `avatars/` folder
- [ ] After restoring, login works and the library shows the items
- [ ] The backup list shows the safety backup created before the restore

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **Back up now** does nothing | A backup is already in progress, or the failure was written to the log | Wait for it to finish; see `sudo journalctl -u starflix` and look for `falha ao fazer o backup` (the log text is in Portuguese) |
| No new backup after 7 days | Interval at **0**, periodic loop turned off (`STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`) or a library scan always in progress | Check **Every** on the Dashboard and the `.env` |
| The old backups are gone | **Keep** was lowered, or the new automatic ones pushed the old ones out | Raise **Keep** and download the ones that matter |
| **The file is not a valid zip.** | Wrong file or incomplete download | Download it again |
| **The backup does not contain the database (starflix.db).** | The zip did not come from StarFlix | Use a backup from the Dashboard |
| **Unexpected entry in the backup: …** | The zip has a file other than `starflix.db` and `avatars/` (someone changed it) | Use the original zip, with nothing added |
| **The backup is corrupted.** | Damaged copy | Use another backup |
| **The backup database failed the integrity check.** / **The backup database could not be read.** | Damaged backup database | Use another backup |
| **Could not make the safety backup before restoring. Nothing was changed.** | Full disk or no permission on `data/backups` | Free up space or fix the permission and try again |
| **The restore failed and the previous state was automatically recovered.** | Error in the middle of the swap | Nothing was lost; check the server log, fix the cause and try again |
| **The restore failed and the previous state could not be recovered automatically. Restore the safety backup … manually.** | The rollback also failed | Restore the safety `.zip` shown, using the command line |
| **Restoring from the site only works when the server was started by run.py (service).** | The server does not run as the installer service | Restore from the command line |
| The server takes a long time to come back after **Restore** | Large database, or the service did not restart | Wait, reload and, if needed, `sudo systemctl status starflix` |
| All the covers are blank | `data/posters/` was not in the backup | See [Restoring without the covers](#restoring-without-the-covers) |
| Items show as **missing** after restoring on another server | The library folders are at another path | Mount the videos at the **same path** or edit the library folder ([Libraries](EN-Libraries)) |

## Next steps

[Updating](EN-Updating) · [Moving to Another Server](EN-Moving-to-Another-Server) · [Security](EN-Security) · [Configuration](EN-Configuration) · [Libraries](EN-Libraries) · [Optimized Versions](EN-Optimized-Versions) · [Troubleshooting](EN-Troubleshooting)
