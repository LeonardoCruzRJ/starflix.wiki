Versão em português: [Estrutura do Projeto](Estrutura-do-Projeto)

A map of the StarFlix V697 (1.0.697) folders and files: where each part of the server, the site, the Android app, the languages and the scripts lives. It serves as a guide for anyone who is going to read the code or contribute.

## Before you begin

- Have read [Architecture](EN-Architecture), to know how the parts talk to each other
- To see the real tree on your server, open the project folder (`/data/starflix` in the default installation, [Installation](EN-Installation))

## Project root

| Item | What it is |
|-|-|
| `README.md` | The repository's storefront: features, screenshots and one-command installation |
| `create.md` | Delivery rules and step list (TODO) of the project |
| `install.sh` | Installer and updater: downloads, installs dependencies and creates the service ([Installation](EN-Installation)) |
| `run.py` | Creates the Flask app, applies the access rule and starts the server ([Architecture](EN-Architecture)) |
| `config.py` | Version, default port, `data/` paths and `STARFLIX_*` variables ([Configuration](EN-Configuration)) |
| `requirements.txt` | Python dependencies: Flask, requests, waitress, zeroconf and segno |
| `server/` | Backend |
| `web/` | Pages and static files of the site |
| `android/` | Phone and TV app |
| `i18n/` | Language catalogs |
| `scripts/` | systemd service, `.env` and utilities |
| `data/` | User data: database, covers, subtitles and others |
| `imagens/` | Screenshots for `README.md` (kept out of the installation) |
| `commit.txt` | Message of the next commit; it does not go to Git |

## `server/`: backend

Each module is a Flask *blueprint*, registered in `run.py`. Grouped by subject:

| Subject | Modules |
|-|-|
| **Base** | `db.py` (connection, migrations), `schema.sql` (tables), `i18n.py`, `i18n_api.py` |
| **Accounts and access** | `auth.py`, `users.py`, `profiles.py`, `account.py`, `library_access.py` |
| **Libraries and scan** | `libraries.py`, `scanner.py`, `scanstate.py`, `probe.py`, `dedupe.py`, `admin_media.py`, `admin_edit.py`, `bulk.py` |
| **Metadata** | `agents.py`, `metadata.py`, `meta_cache.py`, `meta_lang.py`, `tmdb_lists.py`, `images.py`, `people.py` |
| **Playback** | `stream.py`, `playback.py`, `caps.py`, `progress.py`, `pcts.py`, `devices.py`, `optimize.py` |
| **Subtitles and markers** | `subtitles.py`, `subdl.py`, `markers.py`, `trickplay.py` |
| **Browsing** | `browse.py`, `search.py`, `mylist.py`, `collections.py`, `playlists.py`, `smart.py` |
| **Home** | `home_rows.py`, `home_library.py`, `home_tmdb.py`, `home_usage.py`, `admin_home.py` |
| **Apps** | `tv_auth.py`, `tv_api.py`, `phone_auth.py`, `discovery.py` |
| **Administration** | `admin_panel.py`, `admin_server.py`, `branding.py`, `backup.py`, `activity.py` |

> [!NOTE]
> The table shows each module's subject, not a rule of the code. A module can serve more than one screen.

## `web/`: site

| Folder | Contents |
|-|-|
| `web/templates/` | Jinja pages (`base.html`, `home.html`, `library.html`, `login.html`, `admin_*.html` screens) and partials starting with `_` |
| `web/static/css/` | `starflix.css` (site) and `player.css` (player) |
| `web/static/js/` | Plain JavaScript, one file per screen or function, plus `hls.min.js` |
| `web/static/fonts/` | Open Sans and Space Grotesk fonts, with the licenses |
| `web/static/img/` | Logo, brand, site icon and fixed images |

## `android/`: app

A single APK (`com.starflix.app`) for phone and TV.

| Path | Contents |
|-|-|
| `android/app/src/main/java/com/starflix/app/` | Kotlin code |
| `android/app/src/main/res/` | Resources: icons, layouts and texts per language (`values-*`) |
| `android/app/build.gradle.kts` | `versionName` and `versionCode`, equal to the server version |
| `android/starflix.jks` and `android/keystore.properties` | Signing key, created by `build_apk.sh` (never go to Git) |

The Kotlin files are divided into three groups:

| Group | Files |
|-|-|
| **Phone** | `ConnectActivity`, `QrScanActivity`, `WebActivity`, `PlayerActivity`, `PlayerSheet` |
| **TV** | `TvActivity` and the `Tv*` files (home, library, detail, search, menu, *Play next*) |
| **Common** | `ServerDiscovery`, `ServerRefind`, `ServerStore`, `SfApp`, `SystemUi`, `Fmt`, `Txt` |

See also [Android Apps](EN-Android-Apps) and [Building the APK](EN-Building-the-APK).

## `i18n/`: languages

| File | Contents |
|-|-|
| `<language>.json` | One catalog per language: `de-DE`, `en-US`, `es-ES`, `fr-FR`, `it-IT`, `ja-JP`, `pt-BR`, `ru-RU`, `tr-TR` and `zh-CN` |
| `allow.txt` | Exceptions for the `scripts/i18n_check.py` checker |

`pt-BR.json` is the base of the texts; the `android.*` keys generate the app's texts ([Languages](EN-Languages), [Translating StarFlix](EN-Translating-StarFlix)).

## `scripts/`

| File | What for |
|-|-|
| `starflix.service` | Template of the systemd unit; the installer replaces `@DIR@` with the project folder |
| `.env` | `STARFLIX_*` variables; created empty by the installer and preserved on updates ([Configuration](EN-Configuration)) |
| `build_apk.sh` | Builds and signs the APK ([Building the APK](EN-Building-the-APK)) |
| `restore_backup.py` | Restores a backup from the command line ([Backup and Restore](EN-Backup-and-Restore)) |
| `smoke_test.py` | Regression test that uses temporary data and does not touch `data/` ([Development](EN-Development)) |
| `i18n_check.py` | Checks keys, variables, plurals, unused keys and hard-coded text in the languages |
| `i18n_build.py` | Generates the Android texts from `i18n/*.json` |

> [!WARNING]
> `scripts/.env` may contain secrets such as `STARFLIX_SECRET`. Never publish it.

## `data/`: user data

| Folder or file | Contents |
|-|-|
| `starflix.db` | Database ([Database](EN-Database)) |
| `secret.key` | Session signing key |
| `posters/`, `subs/`, `avatars/` | Covers, subtitles and avatars |
| `transcode/`, `optimized/` | HLS segments in progress and optimized versions |
| `backups/` | `.zip` backups ([Backup and Restore](EN-Backup-and-Restore)) |
| `trickplay/`, `branding/` | Seek bar thumbnails and custom logo/animation, created when used |

The `.gitignore` keeps `data/` out of Git: the database, keys, backups and user files never go to the repository.

## Next steps

- [Database](EN-Database)
- [API](EN-API)
- [Development](EN-Development)
