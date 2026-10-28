Versão em português: [Banco de Dados](Banco-de-Dados)

Reference for the tables of the StarFlix V697 (1.0.697) SQLite database: what each one stores, how they connect and what happens when something is deleted. Source: `server/schema.sql` and the migrations in `server/db.py`.

## Before you begin

- Have read [Architecture](EN-Architecture) and [Project Structure](EN-Project-Structure)
- The database is the file `data/starflix.db` (or `STARFLIX_DATA`)

> [!WARNING]
> Editing the database by hand can corrupt it. Stop the service and make a backup first ([Backup and Restore](EN-Backup-and-Restore)). The database stores the **API keys** in plain text, so treat the file and the backups as confidential ([Security](EN-Security)).

## Overview

| Feature | Value |
|-|-|
| Engine | SQLite, in **WAL** mode (readers do not block the writer) |
| Foreign keys | On (`PRAGMA foreign_keys = ON`); most delete in cascade |
| Creation and update | `init_db()` runs `schema.sql` (`CREATE TABLE IF NOT EXISTS`) on every start and then the migrations, which only **add** missing columns |
| Tables | **39**, besides SQLite's own `sqlite_sequence` |
| Dates | A mix of text (`CURRENT_TIMESTAMP`) and seconds since 1970 (`INTEGER`), depending on the table |
| JSON fields | Stored as text: `prefs`, `locks`, `rules`, `info`, `labels`, `caps` and others |

## Accounts and access

| Table | What it stores |
|-|-|
| `users` | Account: unique `username`, `password_hash` (salted hash), `is_admin`, public profile data, `prefs` (JSON) and `session_ver`, which goes up to end the other sessions |
| `profiles` | Each account's profiles (`user_id`, name, avatar) |
| `user_libraries` | Libraries each account can see ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |

## Libraries and settings

| Table | What it stores |
|-|-|
| `libraries` | Name, `type` (`movie`, `show` or `video`), main folder, language, `prefs` (JSON) and `scanned_at` of the last scan |
| `library_folders` | All the folders of each library; `ord` 0 is the main folder |
| `library_unpinned` | Libraries unpinned from the sidebar per account (no row = pinned) |
| `library_order` | Sidebar order per account |
| `library_view_prefs` | Library sorting and filters per profile |
| `settings` | The server's `key`/`value` pairs |

The `settings` table stores, among others, `server_port`, `server_name`, `server_url`, `server_id`, `mdns_enabled`, `hdr_mode`, `hdr_max_height`, `direct_policy`, `backup_days`, `backup_keep`, `backup_last`, `optimize_window`, `optimize_max_gb`, `brand_intro_on`, `brand_intro_sec`, `merge_recent`, `data_lang` and the API keys in the format `api_key_<agent>` (`tmdb`, `tvdb`, `omdb`, `subdl`).

## Catalog

| Table | What it stores |
|-|-|
| `media` | Movies, series and standalone videos. A series has no file: the episodes live in `episodes`. It holds title, year, synopsis, ids (`tmdb_id`, `tvdb_id`, `imdb_id`), cover, ratings, `path` and `info` (analysis result, in JSON) |
| `episodes` | Episodes (`media_id`, `season`, `episode`, `path`, `info`) |
| `seasons` | Each season's own data (title, synopsis, cover); unique per `media_id` + `season` |
| `media_dups` | Repeated files of an item that already exists, which the scan does not add again; they disappear together with the item |
| `credits` | Cast and crew: links `media` (and optionally an episode) to `people`, with `role` (`cast`, `director`, `writer` or `producer`) |
| `people` | People: name, photo, TMDB id, biography and filmography |
| `tags` | Genres, countries and labels of each item (`kind`: `genre`, `country` or `label`) |
| `related` | TMDB recommendations; only the ones that exist in the catalog appear on screen |
| `reviews` | Imported reviews, with author, rating and text |
| `meta_cache` | Metadata already fetched in each language, to reuse when you go back to it |

> [!NOTE]
> The `locks` fields (JSON) of `media`, `episodes`, `seasons` and `collections` mark what the user locked: a locked field is never overwritten by the scan or by TMDB ([Libraries](EN-Libraries)).

## Progress and per-profile usage

| Table | What it stores |
|-|-|
| `progress` | Position and watched state per profile (`item_type`: `movie` or `episode`); composite key of profile, type and item |
| `my_list` | Each profile's My List |
| `stars` | Star rating per profile, from 0 to 10 (half a star = 1) |
| `home_prefs` | Hidden rows and Home order per profile ([Customization](EN-Customization)) |
| `tmdb_lists` | TMDB lists per list, region and language, renewed every 24 h |

## Collections and lists

| Table | What it stores |
|-|-|
| `collections` | Collections of **one** library; `smart`, `rules` (JSON) and `limit_n` for the smart ones |
| `collection_items` | Items of each manual collection |
| `playlists` | Playlists per account and library, also with `smart` and `rules` |
| `playlist_items` | Items and order of each manual list |

See [Collections and Lists](EN-Collections-and-Lists).

## Devices and pairing

| Table | What it stores |
|-|-|
| `tv_codes` | TV pairing codes, with expiry and use |
| `tv_devices` | Authorized TVs: one token per device, stored **only as a hash** |
| `tv_tickets` | 5-minute ticket that the phone hands to the TV, hash only |
| `phone_tokens` | Single-use QR (60 s) and link (24 h), hash only |
| `phone_devices` | Authorized phones, only the token hash |
| `client_caps` | Devices that have already played and what each one decodes |

See [Pairing and Devices](EN-Pairing-and-Devices).

## Playback, subtitles and markers

| Table | What it stores |
|-|-|
| `subtitle_fetch` | Attempts to download a subtitle from SubDL per file and type, with the result (`ok` or `none`) |
| `sub_offset` | Subtitle delay per video and subtitle, the same for all profiles |
| `episode_markers` | Intro and credits markers (`intro` or `credits`), with origin (`manual`, `chapter` or `auto`) and confidence |
| `marker_scan` | Seasons already swept by automatic detection |
| `optimized` | Optimized versions: source, output, `status` (`ok`, `fail` or `skip`), attempts |

See [Subtitles](EN-Subtitles), [Skip Intro and Credits](EN-Skip-Intro-and-Credits) and [Optimized Versions](EN-Optimized-Versions).

## What happens when you delete

| When you delete… | It disappears together |
|-|-|
| An **account** | Profiles, progress, lists, authorized devices, tokens and access |
| A **profile** | Progress, My List, stars and Home preferences |
| A **library** | Folders, items, episodes, seasons, collections, lists and the progress of those items |
| An **item** | Episodes, seasons, credits, markers, tags, duplicates and references in collections and lists |

> [!NOTE]
> `progress`, `stars`, `optimized`, `sub_offset` and `subtitle_fetch` point to items without a foreign key. The progress of removed items is deleted by the code, when a library is removed and during the scan; the other rows can stay orphaned until the next cleanup.

> [!IMPORTANT]
> Changing a library's folder is the same as removing it: progress resets ([Moving to Another Server](EN-Moving-to-Another-Server)).

## Read the database safely

With the service stopped or on another copy of the file, open the database read-only. The installer does not install the `sqlite3` client; install it with `sudo apt install -y sqlite3`.

```bash
sqlite3 -readonly /data/starflix/data/starflix.db ".tables"
```

Expected output: the list of the tables above.

## Verification

Check the integrity of the database, with the service stopped:

```bash
sqlite3 /data/starflix/data/starflix.db "PRAGMA integrity_check;"
```

Expected output:

```text
ok
```

## Next steps

- [API](EN-API)
- [Backup and Restore](EN-Backup-and-Restore)
- [Development](EN-Development)
