Versão em português: [Arquitetura](Arquitetura)

An overview of how StarFlix is built inside: a single Python process that serves the site, the API and the apps, keeps everything in SQLite and calls `ffmpeg` when it needs to convert video. It applies to V697 (1.0.697). You do not need this page to use StarFlix.

## Before you begin

- Know the basic terms ([Glossary](EN-Glossary))
- Have read [Playback](EN-Playback), if you want to understand how video reaches the device

## Overview

```text
  Navegador ──┐                                   ┌─ SQLite  (data/starflix.db)
  App celular ┼─ HTTP ─► waitress ─► Flask (run.py)┼─ arquivos (data/: capas, legendas, backups…)
  App TV ─────┘          (threads)   blueprints   ├─ ffmpeg / ffprobe (subprocessos)
                                                  └─ serviços externos (TMDB, TheTVDB, OMDb, SubDL)
```

The diagram labels are quoted as in the Portuguese page: `Navegador` is the browser, `App celular` the phone app, `arquivos` files, `capas` covers, `legendas` subtitles, `subprocessos` child processes and `serviços externos` external services.

| Part | Role |
|-|-|
| **`run.py`** | Creates the Flask app, registers the modules, applies the access rule and starts the server |
| **`waitress`** | Production server (WSGI), listening on `0.0.0.0`, with `STARFLIX_THREADS` threads (default **64**) |
| **`server/`** | The backend modules, each one a Flask *blueprint* (login, libraries, scanner, stream, etc.) |
| **`web/`** | Pages (Jinja templates) and static files: plain CSS and JavaScript, plus `hls.js` for the player |
| **SQLite** | A single database, `data/starflix.db`, in WAL mode with foreign keys on |
| **FFmpeg** | Called as an external process to analyze (`ffprobe`) and convert video |
| **`android/`** | Phone app (WebView and player) and TV app (Compose for TV) |

The full list of folders and files is in [Project Structure](EN-Project-Structure) and the database tables are in [Database](EN-Database).

## What happens at startup

1. `init_db()` creates the tables and applies the database migrations
2. The API keys (TMDB, TVDB, OMDb, SubDL) and the saved port are read from the database
3. The session key comes from `STARFLIX_SECRET` or from `data/secret.key`, created with `600` permission the first time
4. The blueprints are registered
5. Only when `run.py` runs as the server: the periodic scan, the cleanup, the mDNS announcement and `waitress` start

> [!NOTE]
> The port does not come from an environment variable: it is the one saved in **Settings → Server** (default 32000). Changing it restarts the process ([Server and Network](EN-Server-and-Network)).

## The path of a request

Every request first goes through a gatekeeper function (`gate`), before reaching the module that serves it:

1. **Public routes** pass straight through: `/health`, `/login`, `/setup`, static files, the TV and phone pairing routes, `/api/server-info`, the brand and the language catalog
2. With no user in the database, any other route leads to `/setup`
3. If the request carries `Authorization: Bearer`, the token of a **device** (TV) is used instead of the cookie, and no cookie is written
4. With no session, the request gets an unauthenticated response
5. The session is checked in the database: the user still exists and the session version (`session_ver`) is the current one; that is why changing the password ends the old sessions ([Security](EN-Security))
6. A session opened by a connected phone is valid only while the device is not revoked ([Pairing and Devices](EN-Pairing-and-Devices))
7. With no profile chosen, the site leads to `/profiles` (the TV API answers with an error)

After the module, HTML pages go out with `Cache-Control: no-cache`. Errors on pages become a StarFlix screen; in API calls, they come out as standard HTTP or JSON `{error}`. Unexpected failures are logged as `Erro não tratado em` ([Monitoring and Logs](EN-Monitoring-and-Logs)).

## Data on disk

Everything StarFlix writes lives in `data/` (or in `STARFLIX_DATA`):

| Path | Contents |
|-|-|
| `starflix.db` | Database: accounts, profiles, libraries, items, progress, settings |
| `posters/` | Downloaded covers |
| `subs/` | Subtitles |
| `avatars/` | Avatars |
| `transcode/` | HLS sessions in progress |
| `optimized/` | Optimized versions |
| `backups/` | `.zip` backups |
| `secret.key` | Session signing key |

What goes into the backup is in [Backup and Restore](EN-Backup-and-Restore).

## Background tasks

StarFlix does not use an external queue: they are **threads** inside the same process.

| Task | Frequency | What it does |
|-|-|-|
| Periodic scan | Every `STARFLIX_SCAN_INTERVAL` (default **3600** s; `0` turns it off) | Scans the libraries ([Libraries](EN-Libraries)) |
| Cleanup loop | Every `STARFLIX_TRANSCODE_CLEAN_INTERVAL` (default **60** s; `0` turns it off) | Ends idle transcode sessions and runs the optimized versions queue |
| Inside the loop, hourly | 1 h | Clears cached subtitles and expired TV codes, renews the TMDB lists and checks whether a backup is due |
| mDNS announcement | Continuous | Makes the server visible to the apps ([Server and Network](EN-Server-and-Network)) |
| Manual scan, analysis, backup, optimized version | On demand | Each one runs in its own thread, triggered from the site |

> [!IMPORTANT]
> `STARFLIX_TRANSCODE_CLEAN_INTERVAL=0` turns off the entire loop, including session cleanup, the optimized versions queue and the automatic backup ([Configuration](EN-Configuration)).

## Video

On each playback the server chooses between **direct play**, **remux** and **transcode**, always on the CPU, and limits simultaneous conversions with `STARFLIX_MAX_TRANSCODES` (default **3**). The HLS segments live in `data/transcode` and disappear through session cleanup ([Playback](EN-Playback), [Performance and Tuning](EN-Performance-and-Tuning)).

## The apps

| App | How it works |
|-|-|
| **Browser** | Jinja pages with plain JavaScript; the player uses `hls.js` |
| **Phone** | Opens the site itself in a WebView and uses a native player for video ([Phone App](EN-Phone-App)) |
| **TV** | Native interface in Compose for TV, which talks to the JSON API at `/api/tv/` ([TV App](EN-TV-App)) |

The server and the app share the version numbering: `VERSION` in `config.py` is the app's `versionName` ([Updating the App](EN-Updating-the-App)).

## Design limits

- **One process, one server:** no cluster or load balancing; for more capacity, increase CPU and threads
- **State in memory:** the login block, the transcode sessions and the scan state live in memory and reset on restart ([Security](EN-Security))
- **No HTTPS of its own:** use a reverse proxy ([Server and Network](EN-Server-and-Network))

## Next steps

- [Project Structure](EN-Project-Structure)
- [Database](EN-Database)
- [API](EN-API)
