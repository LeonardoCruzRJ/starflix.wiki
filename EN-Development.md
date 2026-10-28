Versão em português: [Desenvolvimento](Desenvolvimento)

How to set up the environment, run StarFlix V697 (1.0.697) in development mode, run the tests and bump the version on each delivery.

## Before you begin

- Linux with Python 3.10+, `ffmpeg` and `ffprobe` ([Requirements](EN-Requirements))
- The project code ([Manual Installation](EN-Manual-Installation)) and the folder map ([Project Structure](EN-Project-Structure))
- For the Android app: JDK 17 and the Android SDK ([Building the APK](EN-Building-the-APK))

> [!WARNING]
> If StarFlix already runs as a service on the same machine, do not point the development environment at the same `data/` folder: the database, the API keys and the backups are the production ones.

## 1. Install the dependencies

```bash
pip3 install --break-system-packages -r requirements.txt
```

If your `pip` does not recognize `--break-system-packages` (old versions, such as the one in Ubuntu 22.04), run the command without the option.

The dependencies are Flask (3.x), `requests`, `waitress`, `zeroconf` and `segno`.

## 2. Run with separate data

Point `STARFLIX_DATA` at a test folder. The server creates the missing subfolders.

```bash
STARFLIX_DATA=/tmp/starflix-dev python3 run.py
```

`run.py` starts the server with `waitress` on `0.0.0.0`, on the port saved in Settings → Server (default **32000**). There is no environment variable for the port; if the real service already uses 32000, change the port in the test environment's own Settings → Server screen ([Server and Network](EN-Server-and-Network)).

Variables that are useful in development (full list in [Configuration](EN-Configuration)):

| Variable | What it is for in development |
|-|-|
| `STARFLIX_DATA` | Data folder separate from production |
| `STARFLIX_SCAN_INTERVAL` | `0` turns off the automatic scan |
| `STARFLIX_SECRET` | Fixes the session key (otherwise `data/secret.key` applies) |
| `STARFLIX_THREADS` | Number of `waitress` threads (default 64) |

On the first visit, create the administrator at `/setup` ([Getting Started](EN-Getting-Started)).

> [!NOTE]
> The server serves `web/static/` with a `?v=` parameter based on the file's date. After changing CSS or JavaScript, reloading the page is enough; changes in Python require restarting `run.py`.

## 3. Run the tests

### Smoke test

```bash
python3 scripts/smoke_test.py
```

The script goes through the full flow (setup, login, profile, library, scan, search, progress) and the functions added later, with more than 700 checks. It:

- uses a temporary folder as `STARFLIX_DATA` and **does not touch `data/`**;
- clears the TMDB and TVDB keys, so it does not depend on the internet;
- uses Flask's test client and generates short videos with `ffmpeg`; without `ffmpeg`, it creates fake files and media reading fails;
- prints `OK` or `FALHA` for each check and, at the end, `PASSOU` or `FALHOU` with the list of the names that failed (these words are fixed in Portuguese: `FALHA` is failure, `PASSOU` passed and `FALHOU` failed).

The exit code is `0` when everything passes and `1` when something fails.

### Language check

```bash
python3 scripts/i18n_check.py
```

It checks keys, variables, plurals, unused keys and hard-coded Portuguese text in the code. Use `--only PART` to run one part and `-v` for more details. Exit `1` means it found something ([Translating StarFlix](EN-Translating-StarFlix)).

```bash
python3 scripts/i18n_build.py --check
```

It exits with `1` if the generated Android `strings.xml` files differ from the catalogs. Without `--check`, the script rewrites the files.

> [!NOTE]
> There is no automatic test for the Android app. Build it with `scripts/build_apk.sh` and validate it on the device ([Building the APK](EN-Building-the-APK)).

## 4. Follow the code conventions

| Convention | Rule |
|-|-|
| **Interface texts** | Never hard-coded in Portuguese in the code: they go to `i18n/pt-BR.json` and the other languages. `i18n_check.py` reports the literals |
| **Numbered comments** | Comments such as `59.7:` or `60.1:` point to the TODO step in `create.md` that created that piece |
| **Server modules** | Each file in `server/` is a Flask *blueprint* registered in `run.py` ([Architecture](EN-Architecture)) |
| **Public routes** | Every route is protected by default; the exceptions are in the `PUBLIC` list in `run.py` |
| **Database** | Tables in `server/schema.sql` and migrations in `server/db.py` ([Database](EN-Database)) |
| **Generated files** | Do not edit the Android `strings.xml` by hand: run `i18n_build.py` |

## 5. Bump the version

The numbering is single and goes up one unit on each delivery. Server and app share the same number ([Updating the App](EN-Updating-the-App)).

| Where | What to change |
|-|-|
| `config.py` | `VERSION`, for example `"1.0.698"`; it appears in `/api/server-info` ([API](EN-API)) |
| `android/app/build.gradle.kts` | `versionName` (equal to `VERSION`) and `versionCode` (698) |
| `README.md` | Version badge at the top |
| `create.md` | Mark the step as done before packaging |

> [!IMPORTANT]
> Never redeliver with the same number. The TV launcher only replaces the cached icon when `versionCode` or the resources change.

The delivery is a `StarFlix_V{n}.zip` zip, with the root folder `StarFlix_V{n}/` and `create.md` at the root.

## 6. Make the commit

When there is a commit, `commit.txt` at the root holds the message: first line with a short title, then the list of what changed per file or subject. It is in `.gitignore` and does not go to Git.

```bash
git commit -F commit.txt
```

The history uses prefixes in the *Conventional Commits* style, such as `feat(servidor):`, `fix(web):`, `docs:`, `test:` and `chore(release):`.

## Verification

1. `python3 scripts/smoke_test.py` ends with `PASSOU`
2. `python3 scripts/i18n_check.py` and `python3 scripts/i18n_build.py --check` exit with `0`
3. `VERSION`, `versionName` and the `README.md` badge show the same number
4. `curl -s http://localhost:32000/api/server-info` shows the new version (adjust the port if it changed)

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `ModuleNotFoundError` when running | Dependencies not installed | Step 1 |
| `Address already in use` | The port is already in use (maybe by the real service) | Stop the other process or change the port in Settings → Server |
| The smoke test fails on media checks | `ffmpeg` is missing from the `PATH` | Install `ffmpeg` ([Requirements](EN-Requirements)) |
| A change in Python does not show up | `run.py` does not reload by itself | Restart the process |
| The test database has old data | `STARFLIX_DATA` points to a reused folder | Delete the folder or use another one |

## Next steps

- [Contributing](EN-Contributing)
- [Translating StarFlix](EN-Translating-StarFlix)
- [Project Structure](EN-Project-Structure)
