Versão em português: [Monitoramento e Logs](Monitoramento-e-Logs)

This page shows how to see what StarFlix is doing right now (Dashboard and activity icon), how to read the server log, what each line means and how to set up a simple alert for when the server goes down.

## Before you begin

- An **administrator** account for the Dashboard and for the server activity
- `sudo` access to the server for the log (`journalctl`)
- The installer service is called `starflix` ([Installation](EN-Installation))

## What StarFlix shows on the site

### Dashboard

In **Settings → Dashboard**, the top shows the state of the server:

| Item | What it shows |
|-|-|
| **Users**, **Libraries**, **Movies**, **Series**, **Episodes** | Database totals. **Users** and **Libraries** open the management screens |
| Library list | Name and number of items, with the **Scan library files** button (the top one scans all; the refresh icon scans one). During a scan, the button shows **Scanning…** |
| **Backup** card | Last and next backup, and the list of backups ([Backup and Restore](EN-Backup-and-Restore)) |
| **Devices** card | Browsers, phones and TVs that have already played something, with what each one decodes ([Playback](EN-Playback)) |
| **Optimized versions** card | Conversion progress, with **Pause** and **Delete all** ([Optimized Versions](EN-Optimized-Versions)) |

The Dashboard also shows **warnings** when something is missing on the server. Each warning points to what to install:

| Warning | It means | What to do |
|-|-|-|
| **Automatic intro detection is off** | `fpcalc` (chromaprint) is missing | `sudo apt install libchromaprint-tools`. Without it, only the file chapters and manual marking apply ([Skip Intro and Credits](EN-Skip-Intro-and-Credits)) |
| **HDR to SDR conversion unavailable** | `ffmpeg` has neither `tonemapx` nor `zscale`+`tonemap` | Install ffmpeg 7.0 or newer, or a build with libzimg. Without it, HDR on an SDR screen looks washed out ([Playback](EN-Playback#hdr-and-dolby-vision)) |
| **N files in Dolby Vision profile 5** | Conversion to SDR does not guarantee correct colors (it needs libplacebo) | Informational |

### Real-time activity

On a computer, hover over the **Dashboard** icon in the bar: **Now on the server** appears, refreshed **every second** while the mouse is over it.

| Line | When it appears |
|-|-|
| *Library*: *stage*… and the elapsed time | A scan is in progress (stages such as **Analyzing files**, **Identifying movies**, **Downloading posters**) |
| **Otimizando** *title* and the percentage | An optimized version is being generated (this text is fixed in Portuguese in the code) |
| **Fazendo o backup…** | A backup is in progress (this text is fixed in Portuguese in the code) |
| **Transcoding for N playbacks** | There are active transcode sessions |
| **Preparing the next episode** | The server is getting the next episode of a series ready ([Playback](EN-Playback#next-episode-already-ready)) |
| **No activity** | The server is idle |

> [!NOTE]
> The activity only shows for administrators and on screens with a mouse. On the phone and on the TV, use the Dashboard.

### Library scan

In **Edit** on the library, the **Last updated** line shows when the last scan finished. Only **one scan runs at a time** ([Performance and Tuning](EN-Performance-and-Tuning)).

## The server log

The service writes to the systemd **journal**. To read it:

| Command | Use |
|-|-|
| `sudo journalctl -u starflix -f` | Follow live (Ctrl+C exits) |
| `sudo journalctl -u starflix -n 100` | Last 100 lines |
| `sudo journalctl -u starflix --since "1 hour ago"` | Last hour |
| `sudo journalctl -u starflix --since today` | Since midnight |
| `sudo journalctl -u starflix -p warning` | Only warnings and errors |
| `sudo journalctl -u starflix -b` | Since the last boot of the physical server |
| `sudo systemctl status starflix` | Service state and the last lines |

### Line prefixes

The log text is written in Portuguese.

| Line starts with | Where it comes from | Example |
|-|-|-|
| `AAAA-MM-DD HH:MM:SS,mmm starflix.scan:` | Library scan, thumbnails and intro detection | `biblioteca 1: Analisando arquivos…` |
| `[play]` | Decision of each playback: mode and reason | `[play] movie 12: transcode: HDR para SDR` |
| `[stream]` | Failure to start a remux or transcode, with the end of the `ffmpeg` log | `[stream] falha ao iniciar movie 7 (transcode): …` |
| `[warm]` | Failure to prepare the next episode | |
| `[optimize]` | Failure in the optimized version | `[optimize] movie 12: …` |
| `[devices]` | Failure to save the device decoding profile | |
| `Erro não tratado em GET /…` | Unexpected error of a page or API, followed by the traceback | It appears to the user as **Something went wrong** |
| Other warning and error lines (backup, subtitles, mDNS) | Messages in the plain Python format, without a date | `falha ao fazer o backup` |

### Scan lines

Each stage records its start and end with the time spent:

```text
2026-10-27 04:01:12,345 starflix.scan: biblioteca 1: Procurando arquivos…
2026-10-27 04:01:14,872 starflix.scan: biblioteca 1: Procurando arquivos concluído em 2.5 s
2026-10-27 04:01:14,873 starflix.scan: biblioteca 1: Processando itens…
```

In intro detection, each season records lines such as `aberturas: temporada 1 do item 45 — 8 arquivo(s)` and `aberturas: comparação concluída em 12.3 s (7 achada(s))`.

### Playback lines

`[play] <tipo> <id>: <modo>: <motivo>` explains **why** the server chose direct play, remux or transcode:

| Reason | It means |
|-|-|
| `contêiner`, `vídeo`, `10 bits`, `áudio` | The device does not accept that part of the file |
| `HDR` | HDR on an SDR screen |
| `qualidade` | A quality was chosen in the player |
| `faixa de áudio escolhida` | An audio track other than the default one |

More in [Playback](EN-Playback#see-what-the-server-decided).

### What does **not** appear in the log

- **There is no access log.** The server does not write who opened which page or when. For that, use the **reverse proxy** log ([Security](EN-Security))
- **Informational backup and mDNS messages** (such as `backup feito` and `mDNS: anunciando`) do not reach the journal; only **warnings and errors** do. To confirm a backup, look at the **Backup** card on the Dashboard or the `data/backups/` folder
- **Logins**, right or wrong, are not recorded

### The ffmpeg log of each session

Each transcode or remux writes its own `ffmpeg.log` in `data/transcode/<session id>/`. When the start fails, the end of that log goes to the journal and the player shows **Failed to start transcoding**. The folder is deleted with the session (idle for more than `STARFLIX_TRANSCODE_TTL`), so look soon:

```bash
sudo ls -t /data/starflix/data/transcode | head
```

```bash
sudo tail -n 30 /data/starflix/data/transcode/<id>/ffmpeg.log
```

## Check that the server is up

### `/health`

`/health` answers without a login:

```bash
curl -fsS http://127.0.0.1:32000/health
```

```json
{"boot":"a1b2c3d4e5f6","status":"ok"}
```

The `boot` field **changes on every restart** of the server: whoever monitors can detect unexpected restarts by comparing the value between one check and the next.

### External monitor

In tools such as Uptime Kuma, create an **HTTP(s)** monitor for `http://servidor:32000/health` with the keyword `ok`. If the server is behind a proxy, use the proxy address (`https://seu-dominio/health`).

### Simple alert by script

A script for `cron` that fires a command when the server does not answer:

```bash
#!/bin/bash
# /usr/local/bin/starflix-vigia.sh
if ! curl -fsS --max-time 10 http://127.0.0.1:32000/health | grep -Eq '"status": ?"ok"'; then
    logger -t starflix-vigia "StarFlix não respondeu ao /health"
    # coloque aqui o seu aviso (e-mail, Telegram, ntfy...)
fi
```

```bash
sudo chmod +x /usr/local/bin/starflix-vigia.sh
```

```bash
echo '*/5 * * * * root /usr/local/bin/starflix-vigia.sh' | sudo tee /etc/cron.d/starflix-vigia
```

## Space, processes and load

Four commands answer most questions ([Performance and Tuning](EN-Performance-and-Tuning)):

```bash
df -h /data/starflix/data                              # espaço livre onde o StarFlix grava
du -sh /data/starflix/data/*                           # quem ocupa o espaço
pgrep -c ffmpeg                                        # quantos ffmpeg estão rodando
top -b -n 1 | head -n 15                               # CPU e memória agora
```

## The journal size

The journal has a space limit and deletes the oldest lines. To see and limit it:

```bash
journalctl --disk-usage
sudo journalctl --vacuum-size=200M
```

To keep the StarFlix log for longer, adjust `SystemMaxUse` in `/etc/systemd/journald.conf`.

## Verification

- [ ] The Dashboard shows the totals and no unexpected warning
- [ ] `sudo journalctl -u starflix -n 20` shows recent lines
- [ ] When a playback starts, a `[play] …` line appears in the journal
- [ ] During a scan, the **Dashboard** icon shows the stage and the time
- [ ] `curl http://127.0.0.1:32000/health` answers `"status":"ok"`

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| The journal shows nothing from StarFlix | The service name is different, or the service did not start | `systemctl list-units | grep -i starflix`; `sudo systemctl status starflix` |
| I cannot find `backup feito` in the log | Informational backup messages do not reach the journal | Check the **Backup** card on the Dashboard or `data/backups/` |
| I do not know who accessed the server | StarFlix does not record accesses | Use the reverse proxy log |
| The activity icon does not appear | The account is not an administrator, or the device has no mouse | Sign in as an administrator on a computer |
| **HDR to SDR conversion unavailable** warning | `ffmpeg` without `tonemapx` and without `zscale`+`tonemap` | Install ffmpeg 7.0 or newer |
| **Automatic intro detection is off** warning | `fpcalc` is missing | `sudo apt install libchromaprint-tools` |
| **Failed to start transcoding** in the player | `ffmpeg` failed or did not produce the first segment within 90 s | See the `[stream] falha ao iniciar …` line in the journal and the session `ffmpeg.log` |
| **ffmpeg is not installed** | `ffmpeg` is not in the service `PATH` | `sudo apt install ffmpeg` ([Requirements](EN-Requirements)) |
| **Something went wrong** on a page | Unexpected error on the server | Look for `Erro não tratado em` in the journal, right before the traceback |
| `/health` does not answer, but the service is active | The port changed or the proxy points to the wrong address | Check the port in **Settings → Server** ([Server and Network](EN-Server-and-Network)) |

## Next steps

[Performance and Tuning](EN-Performance-and-Tuning) · [Playback](EN-Playback) · [Backup and Restore](EN-Backup-and-Restore) · [Security](EN-Security) · [Server and Network](EN-Server-and-Network) · [Troubleshooting](EN-Troubleshooting)
