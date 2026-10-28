Versão em português: [Migração para Outro Servidor](Migração-para-Outro-Servidor)

This page explains how to take StarFlix to another machine (a new server, a new disk, a VM or a container) **keeping users, profiles, progress, lists, libraries and paired devices**. The key is one point: the videos must stay at the **same path** they had before.

## Before you begin

- `sudo` access to the **old** server and to the **new** one
- The requirements of the new server ([Requirements](EN-Requirements))
- A recent backup of the old server ([Backup and Restore](EN-Backup-and-Restore))
- The videos reachable on the new server **at the same path** where they are today (see the section [The path of the videos](#the-path-of-the-videos))
- A window for the server to be down while you copy

## What comes along and what does not

The `.zip` backup carries the **database** and the **profile photos**. You copy the rest by hand, if you want it:

| Item | Where | In the backup | What to do |
|-|-|-|-|
| Users, profiles, progress, lists, collections, ratings, libraries, API keys, settings, TV and phone pairings, server identifier | `data/starflix.db` | **Yes** | Restore the backup |
| Profile photos | `data/avatars/` | **Yes** | Restore the backup |
| Covers, backgrounds, logos, cast photos and images you uploaded | `data/posters/` | No | **Copy** the folder (or download again, see below) |
| Custom logo and animation | `data/branding/` | No | **Copy** the folder |
| Environment variables | `scripts/.env` | No | **Copy** the file |
| Login session key | `data/secret.key` | No | Copy it to keep users signed in; without it, everyone signs in again |
| Optimized versions | `data/optimized/` | No | They are generated again ([Optimized Versions](EN-Optimized-Versions)) |
| Seek bar thumbnails | `data/trickplay/` | No | They come back with **Generate thumbnails** ([Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails)) |
| Transcode cache and converted subtitles | `data/transcode/`, `data/subs/` | No | Do not copy: they are rebuilt by themselves |
| Videos | The library folders | No | Move or mount them on the new server |

> [!NOTE]
> The database carries the **server identifier**. The phone and TV apps recognize the new server by the same identifier, even at another address ([Android Apps](EN-Android-Apps)).

## The path of the videos

The database stores the **full path** of each movie and episode (for example, `/mnt/filmes/Matrix (1999)/Matrix (1999).mkv`). On the new server, that path must exist and have the same files.

> [!WARNING]
> **Do not fix a different path by changing the library folder on the edit screen.** StarFlix treats that as **removing** the old folder: its items leave the database, **with covers and viewing progress**, and the next scan creates everything from scratch ([Libraries](EN-Libraries#editing-folders-and-deleting)). Make the old path exist on the new server.

Choose how:

| Situation | How |
|-|-|
| Disk or network share | Mount it at the same mount point as on the old server (`/etc/fstab`) |
| The videos are at another path on the new server | Make a `bind mount` of the new path onto the old path |
| Container or VM | Mount the media folder inside it at the same path |

Example of a `bind mount`, if on the new server the videos are at `/dados/filmes` and before they were at `/mnt/filmes`:

```bash
sudo mkdir -p /mnt/filmes
```

```bash
sudo mount --bind /dados/filmes /mnt/filmes
```

For the `bind mount` to last after a reboot, add to `/etc/fstab`:

```text
/dados/filmes  /mnt/filmes  none  bind  0  0
```

Check that **all** the videos appear:

```bash
ls /mnt/filmes | head
```

### The cleanup safeguard

Every scan starts by removing the items whose files are gone. StarFlix has a safeguard: if **no** library folder is available (it does not exist or has no videos), **nothing is removed**. But if the folder exists and **part** of the videos is missing, the items of the missing files leave the database, with their progress. So:

- Mount the videos **before** starting the service
- Only start StarFlix when all the folders are complete

## Step by step

### 1. On the old server

1. In **Settings → Dashboard**, click **Back up now** and wait for the backup to appear in the list
2. Click **Download** and keep the `.zip` off the server ([Backup and Restore](EN-Backup-and-Restore#copy-it-off-the-server))
3. Also copy, to a safe place, the folders and files that are not in the backup:

```bash
cd /data/starflix
sudo tar -czf ~/starflix-extras.tar.gz data/posters data/branding scripts/.env data/secret.key
```

If any of these items does not exist (for example, you never created `scripts/.env` or `data/branding/`), `tar` warns: remove the item from the list and run it again.

4. **Stop the service** so no one else records progress:

```bash
sudo systemctl stop starflix
```

> [!IMPORTANT]
> What was done after the backup does not go to the new server. Stop the old service right after the backup. Also keep it **off** until the end: two servers with the same identifier on the same network confuse the apps.

### 2. On the new server

1. Install StarFlix ([Installation](EN-Installation))
2. **Do not open the site or create an administrator.** The installer leaves the service running, and with no users the first person to open `/setup` becomes the administrator ([Security](EN-Security)). Stop the service right away (step 4) and keep the port closed until you restore
3. Mount the videos at the original path
4. Stop the service:

```bash
sudo systemctl stop starflix
```

5. Copy the backup `.zip` and `starflix-extras.tar.gz` to the new server and restore:

```bash
cd /data/starflix
sudo python3 scripts/restore_backup.py /caminho/do/starflix-AAAAMMDD-HHMMSS.zip
```

6. Put back the folders and files that are not in the backup:

```bash
sudo tar -xzf ~/starflix-extras.tar.gz -C /data/starflix
```

```bash
sudo chmod 600 /data/starflix/data/secret.key /data/starflix/scripts/.env
```

7. Start the service:

```bash
sudo systemctl start starflix
```

```bash
sudo journalctl -u starflix -n 30
```

### 3. Check

1. Open the site at the new address and sign in with your usual account
2. Check **Home**, **My List** and the progress of an item you were watching
3. In **Settings → Libraries**, confirm the folders and the number of items
4. In **Settings → Server**, update the **External address**, if the domain or the public IP changed ([Server and Network](EN-Server-and-Network))
5. Open the TV and the phone: they look for the same server by mDNS and save the new address by themselves ([TV App](EN-TV-App), [Phone App](EN-Phone-App))

### 4. After checking

- Open the port in the firewall of the new server ([Installation](EN-Installation#opening-the-port-in-the-firewall))
- Repoint the reverse proxy and the DNS, if you use a domain ([Server and Network](EN-Server-and-Network#reverse-proxy-and-https))
- If you did not copy `data/posters/`, run **Refresh All Info** on the libraries to download the covers again ([Backup and Restore](EN-Backup-and-Restore#restoring-without-the-covers))
- Only uninstall the old server when the new one is validated ([Uninstalling](EN-Uninstalling))

## The port and address live in the database

The port, the name, the external address and mDNS are saved in the database: the new server starts with the **same values** as the old one. If the saved port is already taken by another service on the new server, StarFlix does not start. With the service stopped, go back to the default port:

```bash
cd /data/starflix
sudo python3 - <<'E'
import sqlite3
c = sqlite3.connect("data/starflix.db")
c.execute("UPDATE settings SET value = '32000' WHERE key = 'server_port'")
c.commit()
E
sudo systemctl start starflix
```

## Changing only the disk or the data folder

If the server is the same and only `data/` changes place, copy the whole folder (`cp -a`, with the service stopped) and point `STARFLIX_DATA` to the new place in `scripts/.env` ([Configuration](EN-Configuration#change-the-data-folder)). There is no need to restore a backup.

## Verification

- [ ] The new server answers at `/health` with `"status":"ok"`
- [ ] You sign in with the same account, without going through `/setup`
- [ ] My List and playback progress are the same as on the old server
- [ ] Items open and play (the videos are at the right path)
- [ ] The TV and the phone connect to the new server
- [ ] The **Backup** card on the Dashboard shows the safety backup created by the restore

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `/setup` appears instead of the login | The database was not restored, or the service started before the restore | Stop the service, restore the backup and start again |
| Items appear but do not play | The video path does not exist on the new server | Mount the videos at the original path (see [The path of the videos](#the-path-of-the-videos)) |
| Items disappeared after the first scan | Part of the videos was not mounted during the scan | Mount everything, scan again; new items created will have zero progress |
| Progress reset after changing the library folder | Changing the folder is the same as removing the old one | Restore the backup and use the `bind mount` |
| The covers are blank | `data/posters/` was not copied | Copy the folder, or use **Refresh All Info** |
| The logo and animation went back to the default | `data/branding/` was not copied | Copy the folder, or upload again in **Settings → Server** ([Customization](EN-Customization)) |
| Everyone has to sign in again | `data/secret.key` (or `STARFLIX_SECRET`) was not copied | Expected; sign in again. To avoid it, copy the key |
| StarFlix does not start after restoring | The saved port is taken | See [The port and address live in the database](#the-port-and-address-live-in-the-database) |
| The TV or the phone cannot find the server | Another network, mDNS blocked, or an old external address | Use the typed address or the QR ([Server and Network](EN-Server-and-Network)) |
| Two servers appear to the apps | The old one is still on with the same identifier | Turn off the old server |
| The restore refuses the file | Damaged `.zip` or from another source | Use a backup made by StarFlix ([Backup and Restore](EN-Backup-and-Restore#common-problems)) |
| The backup is from a newer version than the installed code | The code on the new server is older | Install the current StarFlix version before restoring ([Updating](EN-Updating)) |

## Next steps

[Backup and Restore](EN-Backup-and-Restore) · [Installation](EN-Installation) · [Libraries](EN-Libraries) · [Server and Network](EN-Server-and-Network) · [Security](EN-Security) · [Uninstalling](EN-Uninstalling) · [Troubleshooting](EN-Troubleshooting)
