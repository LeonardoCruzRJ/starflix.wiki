Versão em português: [Atualização](Atualização)

Update StarFlix to the latest version by running **the same command as the installation**. The code is updated, the dependencies are checked and the service restarts; your data stays intact.

## Before you begin

- Note the current version (see [Check the version](#3-check-the-version))
- Make a **backup** (see below)
- Pick a time when nobody is watching: the service **restarts** and playbacks in progress are interrupted

> [!NOTE]
> StarFlix does **not** tell you on its own that a new version is available. Follow the releases in the [repository](https://github.com/LeonardoCruzRJ/starflix) and in the [Changelog](EN-Changelog).

## 1. Make a backup

StarFlix automatically backs up the database every **7 days** and keeps the **4** most recent ones (both configurable in the **Dashboard**). To get a backup right now:

1. Open **Settings → Dashboard** as an administrator.
2. In the **Backup** area, click **Back up now**.

The file goes to `data/backups/starflix-AAAAMMDD-HHMMSS.zip` (the date and time pattern is written in Portuguese: year, month, day, hour, minute, second) and contains the **database** and the **profile pictures**. Copy it off the server if the data is important. More details in [Backup and Restore](EN-Backup-and-Restore).

## 2. Update

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo bash
```

If you installed in another folder, repeat the variable you used at installation:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo STARFLIX_DIR=/opt/starflix bash
```

> [!WARNING]
> **Give the same folder as the installation.** If the default folder differs from the one you used, the installer does not find the existing installation and tries to create another one (or stops with the folder-already-exists error).

### What happens

| Step | Effect |
|-|-|
| `git fetch` + `git pull --ff-only` | Brings in the new code from the branch (`main`, or `STARFLIX_BRANCH`) |
| `pip install -r requirements.txt` | Installs new or updated dependencies |
| `data/` folders and `scripts/.env` | Created only if missing; **nothing is deleted** |
| Service | The `starflix.service` file is **rewritten** and the service is restarted |
| Database | Updated automatically at startup: new columns are added without losing data |
| `/health` | The installer waits for the server to answer and shows the version |

### What is preserved

| Preserved | Why |
|-|-|
| `data/` (database, covers, subtitles, avatars, backups, optimized versions) | Not versioned (`.gitignore`) |
| `scripts/.env` | Not versioned |
| `data/secret.key` | Keeps sessions valid |

> [!IMPORTANT]
> Changes made **by hand** to `/etc/systemd/system/starflix.service` are **lost**, because the installer rewrites the file. To customize the service durably, use a *drop-in*:
> ```bash
> sudo systemctl edit starflix
> ```

## 3. Check the version

Installed version, straight from the API:

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

Or from the code:

```bash
git -C /data/starflix log -1 --oneline
```

Also confirm that the service is active:

```bash
systemctl status starflix
```

Test the server by opening the site, signing in and playing a video.

## 4. Update the apps

The server and the Android app share the same numbering (`1.0.697` on the server = the app's `versionName`). The server installer does **not** update the APK: see [Updating the App](EN-Updating-the-App).

The website in the browser needs nothing: StarFlix versions the static files, so the browser never keeps old JS or CSS.

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| The installer stops at `git pull` or `git checkout` with an error | You edited project files by hand (or there are local commits) | See the section below |
| `Erro: <pasta> já existe e não é um repositório do StarFlix.` | The wrong folder was given | Use the same `STARFLIX_DIR` as the installation |
| `Erro: o serviço não respondeu.` | The service did not start after the update | `journalctl -u starflix -n 50`; if needed, [roll back](#rolling-back-to-a-previous-version) |
| The interface looks broken | Very old browser cache | Reload with `Ctrl+Shift+R` |

### Locally modified files

The installer uses `git pull --ff-only`, which does **not** merge: if you modified versioned files, `git` refuses the update. See what changed:

```bash
git -C /data/starflix status --short
```

Set your changes aside and repeat the update:

```bash
git -C /data/starflix stash
```

After the update, reapply them with `git -C /data/starflix stash pop` and resolve conflicts, if any. If the changes were just experiments, discard them with `git -C /data/starflix checkout -- .` (this **deletes** the local changes).

### Rolling back to a previous version

> [!WARNING]
> New versions can change the database. Rolling back the code **without** rolling back the database may not work. The safe path is to stop the service, roll back the code **and** restore the backup made before the update.

```bash
sudo systemctl stop starflix
```

```bash
git -C /data/starflix log --oneline
```

```bash
git -C /data/starflix checkout NUMERO-DO-COMMIT
```

Restore the earlier backup with `restore_backup.py` ([Backup and Restore](EN-Backup-and-Restore)) and start the service (in the commit step above, replace `NUMERO-DO-COMMIT` with the commit hash):

```bash
sudo systemctl start starflix
```

> [!NOTE]
> Running the installer again returns to the tip of the `main` branch.

## Next steps

[Updating the App](EN-Updating-the-App) · [Backup and Restore](EN-Backup-and-Restore) · [Changelog](EN-Changelog)
