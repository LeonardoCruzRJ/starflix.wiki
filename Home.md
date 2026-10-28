Versão em português: [Home](PT-Home)

<div align="center">

<img src="https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/web/static/img/starflix-logo.svg" alt="StarFlix" width="320">

### Your video server. Your home. Your rules.

</div>

Welcome to the **StarFlix** wiki. StarFlix is your own local media server, with no cloud, and it comes with a website, a **phone** app and an **Android TV** app, all on a single port (default **32000**).

This wiki is the complete manual: installation, configuration, usage, operation and technical reference. For an overview and screenshots, see the [repository README](https://github.com/LeonardoCruzRJ/starflix#readme).

> [!NOTE]
> Documentation for version **1.0.697** (V697). Pages that depend on a version say so at the top.

## Start here

| I want to... | Go to |
|-|-|
| Check whether my server is suitable | [Requirements](EN-Requirements) |
| Install with one command | [Installation](EN-Installation) |
| Install manually or on another distribution | [Manual Installation](EN-Manual-Installation) |
| Create the administrator and the first library | [Getting Started](EN-Getting-Started) |
| Update to a new version | [Updating](EN-Updating) |
| Remove StarFlix | [Uninstalling](EN-Uninstalling) |

## Wiki map

| Section | What you will find |
|-|-|
| **Getting started** | Requirements, installation, getting started, updating and removal |
| **Administration** | Configuration, network, libraries, file names, metadata agents, users, languages |
| **Android apps** | Building the APK, installing on the phone and TV, pairing, updating the app |
| **Using StarFlix** | Playback, subtitles, skip intro, thumbnails, optimized versions, collections |
| **Operation** | Backup and restore, performance, security, logs, moving to another server |
| **Reference** | Troubleshooting, FAQ, architecture, database, API, translation, contributing |

The full index is in the sidebar of every page.

> [!TIP]
> Some pages are still being written. Links to pages not yet published appear in the sidebar as *new page* until they are created.

## StarFlix in 30 seconds

- **100% local:** no relay, no Tailscale, no third-party service account. The internet is only used to fetch metadata and subtitles from the services you configure.
- **Lightweight:** Flask, SQLite and FFmpeg. No Docker, no external database.
- **Flexible playback:** *direct play*, *remux* or *transcode* chosen automatically, with HLS and DASH, subtitles, skip intro and seek bar thumbnails.
- **Native apps:** a single APK for phone and Android TV; the apps find the server on their own on the network (mDNS) or by QR code.
- **10 languages**, with instant switching.

## Getting help

1. Look up the symptom in [Troubleshooting](EN-Troubleshooting) and in the [FAQ](EN-FAQ).
2. Check the logs: `journalctl -u starflix -f`.
3. Open an *issue* in the [repository](https://github.com/LeonardoCruzRJ/starflix/issues) with the version (visible at `/api/server-info`), what you did and the relevant part of the log. **Never paste API keys or passwords.**
