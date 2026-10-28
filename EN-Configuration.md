Versão em português: [Configuração](Configuração)

Configure StarFlix in two places: **environment variables** in the `scripts/.env` file (server limits, folders and intervals) and the site's **Settings** screen (port, API keys, backup, playback). All variables are optional: without them the defaults below apply.

## Where each setting lives

| What you want to change | Where |
|-|-|
| Data folder, session key, transcode limit, threads, scan and cleanup intervals, minimum free space, cover size | Environment variables in `scripts/.env` (this page) |
| Port, server name, external address, mDNS announcement | **Settings → Server** ([Server and Network](EN-Server-and-Network)) |
| TMDB, TheTVDB, OMDb and SubDL keys | **Settings → Agents** ([Metadata Agents](EN-Metadata-Agents)) |
| Backup frequency and count | **Settings → Dashboard** ([Backup and Restore](EN-Backup-and-Restore)) |
| HDR, direct play, maximum height, optimized versions | **Settings → Playback** ([Playback](EN-Playback)) |
| Libraries, users, access and Home highlights | **Settings → Libraries, Users, Library access, Home highlights** |

> [!NOTE]
> The **port** is not an environment variable: it is saved in the database and only changes in **Settings → Server** (range 1024 to 65535, default 32000). The server listens on all interfaces (`0.0.0.0`).

## Before you begin

- `root` access to the server (the `.env` file belongs to `root`)
- Know the installation folder (default `/data/starflix`, see [Installation](EN-Installation))

## Environment variables

| Variable | Default | Effect |
|-|-|-|
| `STARFLIX_DATA` | `data/` inside the installation | Data folder: database, covers, transcode, subtitles, avatars, backups and optimized versions |
| `STARFLIX_SECRET` | generated in `data/secret.key` | Key that signs the site's sessions (cookies) |
| `STARFLIX_MAX_TRANSCODES` | `3` | Maximum simultaneous ffmpeg transcodes. `0` = no limit |
| `STARFLIX_MIN_FREE_GB` | `5` | Minimum free space, in GB, to start a transcode or generate an optimized version. `0` = no check. Accepts decimals (`2.5`) |
| `STARFLIX_THREADS` | `64` | HTTP server threads |
| `STARFLIX_SCAN_INTERVAL` | `3600` | Seconds between automatic library scans. `0` = disabled |
| `STARFLIX_TRANSCODE_TTL` | `600` | Seconds of inactivity until a transcode session is ended and deleted |
| `STARFLIX_TRANSCODE_CLEAN_INTERVAL` | `60` | Seconds between cleanup passes. `0` = disabled (see the warning below) |
| `TMDB_IMG_SIZE` | `w500` | Size of the covers downloaded from TMDB |

### Details of each variable

**`STARFLIX_DATA`.** The database lives in `starflix.db` inside it, and the `posters`, `transcode`, `subs`, `avatars` and `backups` subfolders are created at startup. Use an **absolute** path: a relative path is resolved from the installation folder. When you change the folder, move the contents of the old one first, otherwise StarFlix starts with a new, empty database (see [Change the data folder](#change-the-data-folder)).

**`STARFLIX_SECRET`.** Without it, StarFlix creates `data/secret.key` (permission `600`) on the first start and reuses the file afterwards. Setting the variable makes the server use its value instead of the file. Changing the key **signs out** every browser. Site sessions last 30 days.

**`STARFLIX_MAX_TRANSCODES`.** When the limit is reached, a new transcode gets the "Server busy: simultaneous transcode limit reached" response (HTTP 503). Before that, StarFlix ends the active sessions of the **same user** who made the request (this is what happens when you switch audio or quality). Preloading the next episode never takes anyone's slot. Direct play does not use ffmpeg and does not count.

**`STARFLIX_MIN_FREE_GB`.** The check looks at the free space of the disk where `data/transcode` (transcodes) and `data/optimized` (optimized versions) live. Without the minimum free space, the transcode is refused with a 503 error and the optimization waits.

**`STARFLIX_THREADS`.** Each direct playback and each wait for an HLS segment (up to 30 s) occupies a thread. The default `64` suits most home installations; only raise it if you see stuck requests with many simultaneous users.

**`STARFLIX_SCAN_INTERVAL`.** The first scan runs as soon as the server starts; the following ones, at each interval. With `0`, no automatic scan happens, but you can still scan manually in **Libraries**.

**`STARFLIX_TRANSCODE_TTL`.** A transcode session idle for longer than the TTL has its ffmpeg ended and its files deleted. A transcode folder left by a previous run is removed at startup.

**`TMDB_IMG_SIZE`.** It applies to **new** covers (posters) downloaded from TMDB; the ones already saved do not change.

> [!WARNING]
> `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` disables the server's **entire** periodic loop, not just session cleanup. These stop together: transcode session cleanup, the optimized versions window, subtitle cache cleanup, the refresh of TMDB lists and the **automatic backup check** (done every hour). Only use `0` if you know what you are doing.

> [!CAUTION]
> Numeric values are read at startup, and a value that is not a number (`STARFLIX_THREADS=muitas`, or the empty variable `STARFLIX_THREADS=`) makes the service **fail to start**. See [Common problems](#common-problems).

## Change a variable

1. Edit the file:

```bash
sudo nano /data/starflix/scripts/.env
```

2. Write one variable per line, in the `NAME=value` format:

```text
STARFLIX_MAX_TRANSCODES=2
STARFLIX_SCAN_INTERVAL=7200
STARFLIX_MIN_FREE_GB=10
```

3. Restart the service, because the variables are only read at startup:

```bash
sudo systemctl restart starflix
```

> [!IMPORTANT]
> The format is that of systemd's `EnvironmentFile`: **no** `export`, no spaces around the `=`, and `#` at the start of a line for comments. Quotes are unnecessary for these values.

The service reads the file through `EnvironmentFile=-<folder>/scripts/.env`. The `-` makes the file optional: if it does not exist, StarFlix starts with the defaults. The installer creates an empty `.env` and [Updating](EN-Updating) does **not** change it.

> [!TIP]
> If the `.env` holds `STARFLIX_SECRET`, restrict read access:
> ```bash
> sudo chmod 600 /data/starflix/scripts/.env
> ```

### Scripts run by hand

Commands you run in the terminal, such as `scripts/restore_backup.py`, do **not** read the `.env`: only the systemd service loads it. If you changed `STARFLIX_DATA`, export the variable in your session before running the script:

```bash
export STARFLIX_DATA=/mnt/dados/starflix
```

## Change the data folder

1. Stop the service:

```bash
sudo systemctl stop starflix
```

2. Move the current folder to the new place (same file system or another):

```bash
sudo mv /data/starflix/data /mnt/dados/starflix
```

3. Add to `scripts/.env`:

```text
STARFLIX_DATA=/mnt/dados/starflix
```

4. Start the service:

```bash
sudo systemctl start starflix
```

## API keys

The TMDB, TheTVDB, OMDb and SubDL keys are stored **in the database**, in **Settings → Agents**, and take effect as soon as you save, without a restart. They do **not** go in the `.env`.

An old installation that still has `TMDB_API_KEY`, `TVDB_API_KEY`, `OMDB_API_KEY` or `SUBDL_API_KEY` in the environment has those keys copied into the database **only once**, at the startup where the key had never been configured through the site. After that the database rules: removing a key in the Agents screen keeps it removed, even if the `.env` still contains it. Details in [Metadata Agents](EN-Metadata-Agents).

> [!WARNING]
> The database and the backups hold the API keys. Do not publish or share `starflix.db` or the `.zip` files in `data/backups/`.

## Verification

Confirm that the service started:

```bash
systemctl status starflix
```

See the variables the process **actually received**:

```bash
sudo cat /proc/$(systemctl show -p MainPID --value starflix)/environ | tr '\0' '\n' | grep -E 'STARFLIX|TMDB'
```

```text
STARFLIX_MAX_TRANSCODES=2
STARFLIX_SCAN_INTERVAL=7200
STARFLIX_MIN_FREE_GB=10
```

Only the variables present in the `.env` appear. The ones you did not set use the default from the table.

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| The service does not start after editing the `.env`; the log shows `ValueError` | Invalid numeric value or empty variable (`STARFLIX_THREADS=`) | Fix or delete the line and restart. See the error with `journalctl -u starflix -n 30` |
| The change had no effect | The service was not restarted, or the variable was written with `export` or with spaces | Use `NAME=value` and run `sudo systemctl restart starflix` |
| Login lost in every browser | `STARFLIX_SECRET` set, changed or removed | Expected: sign in again |
| Empty database, libraries gone, first-run screen | `STARFLIX_DATA` points to a new folder without the old contents | Stop the service, move the data or fix the variable |
| 503 "Server busy" error when playing | `STARFLIX_MAX_TRANSCODES` reached | Raise the limit or prefer [direct play](EN-Playback) |
| 503 "Not enough disk space to transcode" error | Less than `STARFLIX_MIN_FREE_GB` free | Free up space on the `data/transcode` disk or lower the value |
| No library is scanned on its own | `STARFLIX_SCAN_INTERVAL=0` | Set an interval in seconds |
| Automatic backup stopped | `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` | Restore the default value (`60`) |

## Next steps

[Server and Network](EN-Server-and-Network) · [Libraries](EN-Libraries) · [Performance and Tuning](EN-Performance-and-Tuning)
