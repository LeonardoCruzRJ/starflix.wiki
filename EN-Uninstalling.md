Versão em português: [Desinstalação](Desinstalação)

Remove StarFlix from the server safely, deciding what to do with the data (database, covers, subtitles, profiles, progress).

> [!CAUTION]
> Deleting the project folder also removes `data/`: **users, profiles, playback progress, libraries, API keys and backups**. There is no way to recover them without a copy. Do step 1 first.

Your video folders are **not** part of the installation, and the steps below do not touch them.

## 1. (Recommended) Keep a copy of the data

If you plan to reinstall or migrate later, copy the most recent backup off the server:

```bash
ls -lh /data/starflix/data/backups/
```

```bash
cp /data/starflix/data/backups/starflix-AAAAMMDD-HHMMSS.zip ~/
```

For a faithful copy of everything (database, covers, subtitles, avatars), stop the service (step 2) and copy the whole folder:

```bash
sudo cp -a /data/starflix/data ~/starflix-data-backup
```

The `.zip` backup from the Dashboard holds the database and the profile pictures; covers, subtitles and optimized versions are **not** included. See [Backup and Restore](EN-Backup-and-Restore) and [Moving to Another Server](EN-Moving-to-Another-Server).

## 2. Stop and disable the service

```bash
sudo systemctl stop starflix
```

```bash
sudo systemctl disable starflix
```

## 3. Remove the systemd unit

```bash
sudo rm /etc/systemd/system/starflix.service
```

```bash
sudo systemctl daemon-reload
```

If you created overrides with `systemctl edit`, remove their folder too:

```bash
sudo rm -rf /etc/systemd/system/starflix.service.d
```

## 4. Remove the project

The installer's default folder:

```bash
sudo rm -rf /data/starflix
```

If you installed somewhere else, use the folder you set in `STARFLIX_DIR`.

> [!WARNING]
> Check the path before running `rm -rf`. To keep the data, **do not** run this step; remove only the code and preserve `data/` and `scripts/.env`.

## 5. (Optional) Remove dependencies

The installer installed `git`, `python3`, `python3-pip`, `ffmpeg`, `curl` and `ca-certificates`, and the Python libraries from `requirements.txt` into the system Python. Other programs may depend on them, so **StarFlix does not remove them**. If you are sure nothing else uses them, remove whichever you want with the package manager.

StarFlix's Python libraries (if your `pip` does not recognize `--break-system-packages`, run it without that option):

```bash
sudo pip3 uninstall --break-system-packages flask waitress requests zeroconf segno
```

> [!NOTE]
> `flask`, `requests` and their dependencies may be used by other programs on the system. When in doubt, leave them installed.

## 6. (Optional) Clean up network and apps

- **Firewall:** if you opened the port, remove the rule (e.g., `sudo ufw delete allow 32000/tcp`)
- **Router:** remove port forwards and DNS entries that pointed to the server
- **Android apps:** uninstall **StarFlix** from the phone and the TV through Android's apps menu. If you plan to reinstall the app, **keep** `android/starflix.jks` and `android/keystore.properties`: without the same signing key you cannot update an app that is already installed ([Building the APK](EN-Building-the-APK))

## Verification

```bash
systemctl status starflix
```

The expected result is `Unit starflix.service could not be found.`

```bash
ss -ltn | grep 32000
```

No output: the port is free.

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `systemctl status starflix` still shows the service | The unit was not removed or `daemon-reload` was not run | Redo steps 2 and 3 |
| Port 32000 is still in use | The service is still active or another program is using the port | Confirm step 2 and see which process uses it with `ss -ltnp \| grep 32000` |

## Reinstalling later

Install again ([Installation](EN-Installation)) and, if you kept the backup, restore it ([Backup and Restore](EN-Backup-and-Restore)).

## Next steps

[Installation](EN-Installation) · [Moving to Another Server](EN-Moving-to-Another-Server)
