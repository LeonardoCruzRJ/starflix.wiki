Versão em português: [API](API)

Reference for the StarFlix V697 (1.0.697) HTTP routes: how to authenticate, the error format and the routes by subject. Source: the `server/` modules and `run.py`.

> [!IMPORTANT]
> StarFlix has **no stable public API**. The routes exist for the site and for the apps, and may change between versions. Use this page to understand how it works or for personal integrations, without expecting compatibility.

## Before you begin

- Have read [Architecture](EN-Architecture), especially the path of a request
- The server address, such as `http://IP:32000` ([Server and Network](EN-Server-and-Network))
- To test, `curl` on your computer

## Authentication

| Who | How it identifies itself |
|-|-|
| **Browser** | `starflix_session` cookie, created at `/login` |
| **Phone app** | Exchanges the device token for a session cookie at `/api/phone/session`, sending `Authorization: Bearer <token>`; the WebView then uses the cookie |
| **TV app** | Sends `Authorization: Bearer <token>` on every call; to choose the profile, it also sends `X-Profile: <id>` |

Protected routes have two levels: **account** (any signed-in user) and **administrator** (`/admin/...`, and some actions on other routes). Anyone who is not an administrator gets **403**. Almost all account routes also require a **chosen profile** (`POST /profiles/<id>/select`).

Example of a login and an authenticated call:

```bash
curl -c cookies.txt -d "username=admin&password=SENHA" http://IP:32000/login
```

```bash
curl -b cookies.txt http://IP:32000/health
```

> [!NOTE]
> The exact format of the `/login` body is that of the screen's form. If in doubt, copy the request from the browser tools (*Network* tab).

## Response and error format

| Situation | Response |
|-|-|
| Success | JSON specific to each route, or HTML on pages |
| API error | JSON `{"message": "...", "error": "...", "code": "key", "vars": {...}}` with the HTTP status (`code` and `vars` only when they exist; `error` repeats `message`) |
| Missing or expired session | **401** in JSON on API routes; on pages, a redirect to `/login` |
| Nonexistent page or error on a page | StarFlix error screen, with status 400, 403, 404, 405, 429 or 500 |

The message comes in the user's language ([Languages](EN-Languages)). To handle errors in code, use the `code` field, which is stable within a version, and not the text.

## Public routes (no login)

| Route | What it does |
|-|-|
| `GET /health` | `{"status": "ok", "boot": "<boot id>"}` |
| `GET /api/server-info` | `app`, `id`, `name`, `version`, `port`, `urls` (`external` and `local`) and `mdns`. Open CORS; **60 requests per minute per IP** |
| `GET /setup` and `POST /setup` | Creation of the first administrator; only works with no users |
| `GET /login`, `POST /login`, `GET /logout` | Sign in and out |
| `GET /api/i18n/<language>` and `POST /api/i18n/set` | Language catalog and language switch |
| `GET /brand/<kind>` | Logo and intro animation |
| `/api/tv/code`, `/api/tv/code/<poll>`, `/api/tv/claim` | TV pairing |
| `/c/<token>`, `/api/phone/claim`, `/api/phone/session`, `/api/phone/tv-ticket`, `/api/phone/me` | Phone pairing |

## TV pairing

The TV talks to the server without a session, in this order:

1. `POST /api/tv/code` (optional body `{"name": "..."}`) returns `code`, `poll`, `url` and `expires_in`. Limit of **10 requests per 10 minutes per IP**
2. The person types the code at `/tv` or reads the QR, already signed in
3. The TV repeats `GET /api/tv/code/<poll>`: `pending`, then `authorized` with `token` (**delivered only once**) or **410** (`expired` or `used`)
4. From then on, the TV uses `Authorization: Bearer <token>`

The database stores only the hash of the token ([Database](EN-Database), [Pairing and Devices](EN-Pairing-and-Devices)).

## Playback

`<kind>` is `movie` or `episode`.

| Route | What it does |
|-|-|
| `POST /stream/<kind>/<id>/play` | Decides the mode and returns `mode` and `url` (direct play or HLS). Accepts parameters such as `mode=safe`, `mode=hls`, `tv=1` and the device's capabilities |
| `GET /stream/<kind>/<id>/direct` | Original file, with Range support (206 response) |
| `POST /stream/<kind>/<id>/hls` and `/dash` | Starts or reuses the session and returns the playlist URL |
| `GET /stream/hls/<sid>/<name>` and `/stream/dash/<sid>/<name>` | Segments and playlists of the session |
| `POST /stream/session/<sid>/stop` | Ends the transcode session |
| `GET /download/movie/<id>` | Downloads the movie's original file |
| `POST /progress/<kind>/<id>` | Saves the position (`position`, in seconds); the player sends it every **10 s**. Above 90% it marks as watched |
| `POST /progress/<kind>/<id>/watched` | Sets or clears the watched state |
| `GET /continue` and `GET /next/episode/<id>` | Continue watching and next episode |

Relevant error responses: **415** with `err.arquivo_sem_video`, **503** for the transcode limit or lack of space ([Playback](EN-Playback)).

## Subtitles, markers and thumbnails

| Route | What it does |
|-|-|
| `GET /stream/<kind>/<id>/subs` | Lists the video's subtitles |
| `GET /stream/<kind>/<id>/subs/<sid>.vtt` and `.../subs/emb/<index>.vtt` | External or embedded subtitle, in WebVTT |
| `POST /stream/<kind>/<id>/subs/offset` | Saves the subtitle delay |
| `POST /stream/<kind>/<id>/subs/search` and `/subs/pick` | Search and choice on SubDL |
| `POST /stream/<kind>/<id>/subs/remove` | Removes the downloaded subtitle (**administrator**) |
| `GET /markers/episode/<id>` | Intro and credits markers |
| `POST /admin/markers/episode/<id>` and `.../season` | Saves the markers (**administrator**) |
| `GET /trickplay/<kind>/<id>/manifest.json` and `/<n>.jpg` | Seek bar thumbnails |

See [Subtitles](EN-Subtitles), [Skip Intro and Credits](EN-Skip-Intro-and-Credits) and [Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails).

## Browsing and catalog (account)

| Group | Routes |
|-|-|
| **Pages** | `/`, `/library/<id>`, `/movie/<id>`, `/show/<id>`, `/episode/<id>`, `/show/<id>/season/<n>`, `/collection/<id>`, `/playlist/<id>`, `/people/<id>`, `/search` |
| **Images** | `/poster/<id>`, `/backdrop/<id>`, `/logo/<id>`, `/square/<id>`, `/thumb/<id>`, `/still/<id>`, `/season-poster/<id>/<n>`, `/person/<id>` |
| **Home** | `GET /home/rows` and `GET /home/row/<key>` |
| **My List and stars** | `/mylist`, `POST` and `DELETE /list/<id>`, `POST /stars/<kind>/<id>` |
| **Playlists** | `/playlists` (`GET` and `POST`), `/playlists/<id>/items`, `DELETE /playlists/<id>` |
| **Bulk actions** | `POST /bulk/<action>` with `{"ids": [...]}` |
| **Profiles and account** | `/profiles/...` (create, choose, edit, delete), `/account/...` (photo, profile, password, settings) |

## TV API (`/api/tv/...`)

JSON routes that are read-only plus simple actions, for the TV's native interface. All require the device's `Bearer` and, once the profile is chosen, the `X-Profile` header.

| Route | What it returns |
|-|-|
| `GET /api/tv/profiles` and `POST /api/tv/profile/<id>` | The account's profiles and the profile choice |
| `GET /api/tv/home`, `/continue`, `/watchnext` | Home, continue watching and the *Play next* row |
| `GET /api/tv/libraries` and `/library/<id>` | Libraries and their items |
| `GET /api/tv/movie/<id>`, `/show/<id>`, `/show/<id>/season/<n>`, `/episode/<id>` | Details |
| `GET /api/tv/collection/<id>`, `/playlists`, `/playlist/<id>`, `/mylist` | Collections, lists and My List |
| `GET /api/tv/search` | Search |
| `POST /api/tv/watched/<kind>/<id>` | Marks as watched |
| `POST /api/tv/logout` | The TV signs itself out: the device is deleted and the token stops working immediately |

## Administration

All of them require an **administrator** account. These are the main ones:

| Subject | Routes |
|-|-|
| **Users and access** | `/admin/users...`, `/admin/access...` |
| **Libraries** | `/admin/libraries...` (create, edit, scan, analyze, thumbnails, optimize, empty trash), `/admin/browse` (folder picker) |
| **Items** | `/admin/item/<kind>/<ref>/...` (edit, images, refresh, unlink, delete, access) and `/admin/media/<id>/match` |
| **Agents** | `/admin/agents...` (add, test and delete keys) |
| **Server** | `/admin/server...`, `/admin/server/brand...`, `/admin/playback...`, `/admin/home...` |
| **Operation** | `/admin/backup...`, `/admin/optimize...`, `/admin/devices...`, `/admin/activity`, `/admin/scan-state` |
| **Collections** | `/admin/collections...` |

## Verification

Check that the server responds and announces the expected version:

```bash
curl -s http://IP:32000/api/server-info
```

Expected output (example, with your values):

```text
{"app":"starflix","id":"...","mdns":true,"name":"StarFlix","port":32000,"urls":{"external":"","local":["http://192.168.0.10:32000"]},"version":"1.0.697"}
```

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **401** on an API route | No cookie, expired session or revoked token | Sign in again or redo the pairing ([Troubleshooting](EN-Troubleshooting)) |
| Response redirecting to `/profiles` | A profile still needs to be chosen | `POST /profiles/<id>/select` (or `X-Profile` on the TV) |
| **403** on `/admin/...` | The account is not an administrator | Use an administrator account |
| **429** | Request limit per IP exceeded | Wait; behind a proxy, the limit applies to everyone together ([Server and Network](EN-Server-and-Network)) |
| `curl` shows HTML instead of JSON | A page route, or no session | Use an API route and send the cookie |

## Next steps

- [Development](EN-Development)
- [Database](EN-Database)
- [Architecture](EN-Architecture)
