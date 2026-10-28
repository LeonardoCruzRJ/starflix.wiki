Versão em português: [Requisitos](Requisitos)

What the server, the network and your devices need to run StarFlix.

## Server

| Item | Requirement |
|-|-|
| System | **Linux**. The [installer](EN-Installation) requires **Debian or Ubuntu** (`apt`) with **systemd**. Other distributions: [manual installation](EN-Manual-Installation) |
| Python | **3.10 or later** (Debian 12+ and Ubuntu 22.04+ already ship it) |
| FFmpeg | `ffmpeg` e `ffprobe` no `PATH`. **Version 5 or later recommended** (see below) |
| Git | Required to install and update with the installer |
| Permissions | `root` (or `sudo`) to install. The service runs as `root` |
| Disk | Space for `data/` (database, covers, subtitles, backups) and **at least 5 GB free** for `data/transcode` (configurable limit) |
| Port | **32000/TCP** by default (configurable in **Settings → Server**, from 1024 to 65535) |

The installer installs `git`, `python3`, `python3-pip`, `ffmpeg`, `curl` and `ca-certificates` by itself. The Python dependencies come from `requirements.txt`:

| Package | Version | Purpose |
|-|-|-|
| `flask` | 3.x | Web server |
| `waitress` | 3.x | Production server (WSGI) |
| `requests` | 2.31+ | Queries to TMDB, TheTVDB, OMDb and SubDL |
| `zeroconf` | 0.130+ | mDNS announcement so the apps can find the server |
| `segno` | 1.6+ | Pairing QR codes |

### FFmpeg version

| Version | Status |
|-|-|
| **5.0+** | Recommended: StarFlix throttles HLS writing (`-readrate`) |
| 4.x (e.g., Ubuntu 22.04) | Works, without that throttle |
| **7.0+** (`tonemapx`) or any version with `zscale` + `tonemap` (libzimg) | Required for **HDR → SDR tone mapping** on CPU. Without either one, tone mapping is not applied |

StarFlix detects on its own what your FFmpeg offers. To see the installed version:

```bash
ffmpeg -version
```

### Optional

| Item | Effect |
|-|-|
| `fpcalc` (package `libchromaprint-tools`) | Generates the audio fingerprint for automatic intro/credits detection. Without it, StarFlix tries FFmpeg's `chromaprint` muxer; without either, automatic detection is unavailable |

## Capacity

There is no official CPU or memory requirement: it depends on how many videos need **transcode** at the same time. Direct play and remux use little CPU.

| Setting | Default | Where |
|-|-|-|
| Simultaneous transcodes | 3 (`0` = no limit) | `STARFLIX_MAX_TRANSCODES` |
| Minimum free space in `data/transcode` | 5 GB (`0` = no limit) | `STARFLIX_MIN_FREE_GB` |
| Server threads | 64 | `STARFLIX_THREADS` |

See [Configuration](EN-Configuration) and [Performance and Tuning](EN-Performance-and-Tuning).

## Network

| Need | Detail |
|-|-|
| Server access | Port **32000/TCP** (or the one you choose) open to your local network |
| Automatic discovery | mDNS (multicast) on the local network, service `_starflix._tcp`. Guest Wi-Fi with client isolation and separate VLANs block mDNS; in that case, use a QR code, a link or a typed address ([Pairing and Devices](EN-Pairing-and-Devices)) |
| Internet | **Only** for metadata and subtitles (TMDB, TheTVDB, OMDb, SubDL), if you set those services up. Watching does not need it |

## External service accounts (optional)

| Service | Use | Required? |
|-|-|-|
| [TMDB](https://www.themoviedb.org/settings/api) | Movies, series, covers, Home lists | Recommended |
| [TheTVDB](https://thetvdb.com/api-information) | Episode titles and synopses | Optional |
| [OMDb](https://www.omdbapi.com/apikey.aspx) | IMDb / Rotten Tomatoes ratings | Optional |
| [SubDL](https://subdl.com) | Automatic subtitle download | Optional |

You add the keys **after** installation, in the site itself: see [Metadata Agents](EN-Metadata-Agents).

## Browser

Any modern browser with HTML5 video support. StarFlix includes `hls.js` for HLS where the browser cannot play HLS on its own.

## Android devices

| Device | Requirement |
|-|-|
| Phone | Android **7.0 (API 24)** or later |
| TV | Android TV / Google TV with Android 7.0 or later. The launcher's **Play next** row requires Android **8.0** or later |
| To build the APK | **JDK 17** and **Android SDK** ([Building the APK](EN-Building-the-APK)) |

## Next steps

[Installation](EN-Installation)
