Versão em português: [Desempenho e Ajustes](Desempenho-e-Ajustes)

StarFlix puts load on four places: the **CPU** (transcode, HDR tone-map, generating optimized versions and thumbnails), the **disk** (the `data/transcode` folder, the database and reading the videos), the **network** (the stream of each playback) and the **threads** of the HTTP server. This page shows how to find out which one is at its limit and which adjustment fixes it, in the order worth trying.

## Before you begin

- SSH access to the server, with `sudo`
- Know how many CPU cores the server has and whether `data/` is on an SSD or an HDD
- The variables mentioned here live in `scripts/.env` and need `sudo systemctl restart starflix` ([Configuration](EN-Configuration))

## Where the server spends resources

| Resource | Who uses it | What relieves it |
|-|-|-|
| **CPU** | Transcode and HDR tone-map (`ffmpeg` with `libx264`, **CPU only**: StarFlix does not use the GPU); generating optimized versions; seek bar thumbnails; intro detection | Avoid transcoding, limit sessions, use optimized versions |
| **Disk** | Segments in `data/transcode/`; the `starflix.db` database; reading the videos (direct play, remux and transcode) | `data/` on an SSD, free space, lower TTL |
| **Network** | Each playback: the file stream (direct play) or the rate of the chosen quality | Lower quality on remote devices |
| **Threads** | Each direct playback and each wait for an HLS segment takes a thread | `STARFLIX_THREADS` |

## 1. Avoid transcoding

The adjustment that saves the most CPU is **not re-encoding**. The order of cost, from cheapest to most expensive:

| Mode | CPU | When it happens |
|-|-|-|
| **Direct play** | Almost none | The device accepts the file as it is |
| **Remux** | Low (`-c:v copy`) | The video works, but the container does not |
| **Transcode** | **High** (`libx264 -preset veryfast`) | The video does not work, a **quality** was chosen, HDR on an SDR screen |

See how the server decides in [Playback](EN-Playback). What to do to fall into transcode less often:

- **Keep the devices reporting what they accept.** **Direct play** on **Automatic** uses the device profile; **Conservative** is stricter and sends more content to transcode ([Playback](EN-Playback#settings--playback))
- **Generate optimized versions** (H.264 8-bit and AAC in `mp4`) for the devices that fall into transcode most often, overnight ([Optimized Versions](EN-Optimized-Versions))
- **Leave the quality on Original** when the network can handle it: choosing **1080p**, **720p** or **480p** always forces transcode
- **Limit HDR.** In **Settings → Playback**, setting **Maximum height when converting** to **1080** (default) or **720** scales the video down **before** the tone-map, which is the expensive part. With a 4K source, it is the difference you feel most
- **Do not count on Never convert to save CPU:** the option only stops forcing the tone-map; if the file is re-encoded for another reason, it still applies. What reduces CPU is the maximum height

## 2. Limit simultaneous transcodes

`STARFLIX_MAX_TRANSCODES` (default **3**) is the main brake on the CPU. Pick the value by **measuring**, not guessing:

1. Play a movie at **1080p** (forces transcode) and open `top` or `htop` in another terminal
2. Look at the CPU usage of the `ffmpeg` process
3. Divide the available CPU by that usage: that is how many sessions fit comfortably
4. Leave a margin for the rest of the server (scans, thumbnails, other services)

```bash
top -b -n 1 | grep ffmpeg
```

With the limit reached, the person who asks for a new transcode gets **Server busy: simultaneous transcode limit reached**. Before that, the server ends the **user's own** sessions (changing audio or quality does not take an extra slot), and preparing the next episode never takes anyone's slot.

> [!TIP]
> `0` removes the limit. Only do that on a dedicated server with CPU to spare: many transcodes together make **all** playbacks stutter, not just the last one.

The `ffmpeg` of the sessions reads the file at up to **4×** the playback speed (`-readrate 4`, when ffmpeg supports it) and cuts the video into **6-second** segments. This means each session works **ahead** of the viewer and can finish the whole movie before the playback ends.

## 3. Take care of the transcode disk

The segments live in `data/transcode/` and are **not** deleted while the session exists. The math is simple:

| Quality | Video | AAC audio | Per hour of movie |
|-|-|-|-|
| 1080p | 8 000 kbps | 160 kbps | about **3.6 GB** |
| 720p | 4 000 kbps | 160 kbps | about **1.9 GB** |
| 480p | 1 500 kbps | 160 kbps | about **0.75 GB** |
| Original re-encoded | no rate cap | 160 kbps | depends on the file |

Because the session can run ahead through the whole movie, **each 1080p session can take up several GB**. The adjustments:

| Adjustment | Default | When to change it |
|-|-|-|
| `STARFLIX_MIN_FREE_GB` | 5 | The transcode is **refused** with less than this free in `data/transcode`. Raise it (10 or more) if the disk is small and the server has other tasks |
| `STARFLIX_TRANSCODE_TTL` | 600 s | Seconds idle until the session is deleted. Lower it (for example, **300**) on a tight disk; the cost is redoing the transcode for whoever pauses for a long time |
| `STARFLIX_TRANSCODE_CLEAN_INTERVAL` | 60 s | **Do not use `0`**: it also turns off the automatic backup and other routines ([Configuration](EN-Configuration)) |
| Location of `data/` | `data/` in the installation | Point `STARFLIX_DATA` to an **SSD** with plenty of space ([Configuration](EN-Configuration#change-the-data-folder)) |

A **next episode** session that nobody claims is ended after **5 minutes**.

> [!NOTE]
> `data/transcode/` and `data/optimized/` live inside `STARFLIX_DATA`: there is no way to send them to different disks. If you need more space for the optimized ones, use **Optimized versions limit** in **Settings → Playback** ([Optimized Versions](EN-Optimized-Versions)).

## 4. Database

StarFlix uses **SQLite** in **WAL** mode (readers do not block the writer), with `synchronous = NORMAL` and a wait of up to **30 seconds** for a write that finds the database busy.

- Keep `data/` on a **local disk**, preferably an SSD. SQLite in a **network** folder (NFS/SMB) is not recommended: file locking on those systems is unreliable
- The videos, on the other hand, can live on a NAS or a network mount
- The backup takes a consistent copy of the database without stopping the server ([Backup and Restore](EN-Backup-and-Restore))

## 5. HTTP server threads

`STARFLIX_THREADS` (default **64**) is the number of requests handled at the same time. **Each direct playback** and **each wait for an HLS segment** (up to 30 s) takes one thread for as long as it lasts.

| Symptom | Likely cause |
|-|-|
| Pages and covers are slow at busy times, the CPU is idle | Threads exhausted |
| Almost everything works, only playback stutters | CPU or network, not threads |

Raise the value in steps (for example, **96**, then **128**) and watch the result. Extra threads do not fix a disk or network bottleneck.

## 6. Library scans and background work

StarFlix does **one scan at a time** and, in each library, the steps run in sequence (look for files, process items, analyze, identify, download covers and subtitles, detect intros, generate thumbnails).

| Task | How it weighs | How to adjust |
|-|-|-|
| **Automatic scan** | Walks the folders and analyzes what has no information yet (`ffprobe`, up to 60 s per file) | `STARFLIX_SCAN_INTERVAL` (default 3600 s). Large library on a slow NAS: **7200**, **21600** or `0` (manual only) |
| **First scan** | The heaviest: analyzes and identifies **all** items, downloading covers | Run it at a quiet time and let it finish before inviting users |
| **Later scans** | Only what changed or was not analyzed yet | Usually fast |
| **Seek bar thumbnails** | `ffmpeg` at `nice 19`, one item at a time | Leave automatic generation off on a weak server ([Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails)) |
| **Optimized versions** | `x264 -preset medium -crf 20` at `nice 19` and `ionice -c3` | Use a time window and **Optimized versions limit** ([Optimized Versions](EN-Optimized-Versions)) |

- The **optimized versions** **wait** while a transcode is running and stop outside the time window, so they do not compete with whoever is watching
- On a very large library or a slow NAS, use `STARFLIX_SCAN_INTERVAL=0` and run the manual scan only when you add files ([Libraries](EN-Libraries))

## Recipes by server type

| Scenario | `MAX_TRANSCODES` | `THREADS` | `SCAN_INTERVAL` | Other adjustments |
|-|-|-|-|-|
| **Mini PC or weak NAS** | 1 | 64 | 21600 | No automatic thumbnails; optimized versions overnight; **Maximum height when converting** at 720 |
| **Home server (default)** | 3 | 64 | 3600 | Nothing to change |
| **Strong CPU, several users** | 4 to 6, according to the measurement | 96 to 128 | 3600 | `data/` on an SSD; `MIN_FREE_GB=10` |
| **Small data disk** | 2 | 64 | 3600 | `MIN_FREE_GB=10`, `TRANSCODE_TTL=300`, low **Optimized versions limit** |

These numbers are a starting point. The measurement in section 2 is worth more than any table.

## Measure and follow along

```bash
# Sessões de transcode em andamento
pgrep -c ffmpeg

# Espaço usado por transcode e otimizadas
du -sh /data/starflix/data/transcode /data/starflix/data/optimized

# Espaço livre onde o StarFlix grava
df -h /data/starflix/data

# O que o servidor está dizendo agora
sudo journalctl -u starflix -f
```

Each session has an `ffmpeg.log` in its own folder inside `data/transcode/`, with the reason for any failure. More in [Monitoring and Logs](EN-Monitoring-and-Logs).

## Verification

- [ ] `top` shows `ffmpeg` below the total number of cores with the number of sessions you expect
- [ ] `df -h` shows well over `STARFLIX_MIN_FREE_GB` free on the `data/` disk
- [ ] A playback at **1080p** starts within a few seconds
- [ ] With the session limit reached, the **Server busy** message appears only for the extra session
- [ ] After editing the `.env`, the service starts without errors (`systemctl status starflix`)

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| All playbacks stutter at the same time | More transcodes than the CPU can handle | Lower `STARFLIX_MAX_TRANSCODES`; use optimized versions and **Original** where possible |
| Playback is slow to start on 4K HDR movies | Tone-map on the CPU | **Maximum height when converting** at 1080 or 720; check `ffmpeg` with `tonemapx` or `zscale` ([Playback](EN-Playback#hdr-and-dolby-vision)) |
| **Server busy: simultaneous transcode limit reached** | `STARFLIX_MAX_TRANSCODES` is full | Wait for a session to end or raise the limit based on the measurement |
| Transcode refused for lack of space | Less than `STARFLIX_MIN_FREE_GB` free in `data/transcode` | Free up space, lower `STARFLIX_TRANSCODE_TTL` or move `data/` to a bigger disk |
| `data/transcode` keeps growing | Live sessions, or cleanup turned off (`STARFLIX_TRANSCODE_CLEAN_INTERVAL=0`) | Restore the default interval (**60**) and restart |
| Home and covers load slowly with many people | Threads exhausted, or `data/` on a slow disk | Raise `STARFLIX_THREADS`; move `data/` to an SSD |
| The server is slow during a scan | Scan of a large library on a NAS | Raise `STARFLIX_SCAN_INTERVAL` or use `0` and a manual scan at a quiet time |
| The optimized versions do not advance | A transcode is running, the time window has not arrived or the limit was reached | See [Optimized Versions](EN-Optimized-Versions#follow-along-on-the-dashboard) |

## Next steps

[Configuration](EN-Configuration) · [Playback](EN-Playback) · [Optimized Versions](EN-Optimized-Versions) · [Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails) · [Libraries](EN-Libraries) · [Monitoring and Logs](EN-Monitoring-and-Logs) · [Security](EN-Security)
