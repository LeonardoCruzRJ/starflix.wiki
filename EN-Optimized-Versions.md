Versão em português: [Versões Otimizadas](Versões-Otimizadas)

An **optimized version** is a copy of the movie or episode in a format that practically every device plays directly (H.264, up to 1080p, stereo AAC audio). StarFlix generates it by itself during low-usage hours, so weak devices do not need *transcoding* at watch time. The original file is never changed. This page explains when it is created, how to control it and how to fix problems.

## Before you begin

- `ffmpeg` and `ffprobe` installed ([Requirements](EN-Requirements))
- Files already analyzed by the scanner ([Libraries](EN-Libraries)); an item without analysis does not enter the queue
- Free space in `data/optimized` ([Configuration](EN-Configuration)): generation only starts if at least `STARFLIX_MIN_FREE_GB` is free (5 GB by default)
- An **administrator** account to configure, request and remove

## What is generated

| Item | Value |
|-|-|
| File | `data/optimized/<type>/<id>.mp4` (`movie` or `episode`, and the item number) |
| Video | H.264 `high` profile, level 4.1, 8-bit, 4:2:0, **up to 1080p** (`crf 20`, `preset medium`) |
| Audio | Only the **first track**, in stereo AAC at 160 kbps |
| Subtitles | None: they keep coming from the original's files and tracks ([Subtitles](EN-Subtitles)) |
| Start | `faststart`: the file starts playing without downloading everything |

Three cases change the work:

- **Video already in 8-bit H.264, SDR and up to 1080p:** the video is **copied** (fast, in minutes); only the audio is redone
- **Other videos** (HEVC, 10-bit, above 1080p): are **re-encoded**, which can take hours per file
- **HDR and Dolby Vision:** are converted to SDR (tone-map), scaled down to 1080p at most. Without a tone-map filter in `ffmpeg`, the item is **skipped**, because the colors would come out wrong ([Playback](EN-Playback#hdr-and-dolby-vision))

After generating, StarFlix checks the output: duration within 1 second of the original, H.264 video and `yuv420p`. If anything fails, the file is discarded.

## When StarFlix uses them

On playback, if the original **would not play directly** on the device and a **valid** optimized version exists, the server delivers it in direct play. The conditions are in [Playback](EN-Playback#optimized-versions) (no quality chosen, default audio track and a device that accepts `mp4`, H.264 and AAC).

The version stops being valid when the original changes **size or date** or when the optimized file disappears. In that case it is deleted on the next play attempt and the item goes back to the queue.

## Automatic generation

Automatic generation only happens if you **mark devices** and it respects a **schedule**.

### 1. Mark the devices

On the Dashboard, in the **Devices** card, check **Must play without transcoding** on the devices that cannot receive conversion ([Pairing and Devices](EN-Pairing-and-Devices)). Candidates are the items that one of those devices would only play with remux or transcode. **With no device marked, the automatic queue stays empty.**

### 2. Set the schedule and the limit

In **Settings → Playback**:

| Option | Default | Effect |
|-|-|-|
| **Optimize from** / **to** | 02:00 to 07:00 | Window in which the server converts, in the **server's local time**. It can cross midnight (for example, 23:00 to 06:00). **Start equal to end** = all day |
| **Optimized versions limit (GB, 0 = no limit)** | 0 | When the total gigabytes taken by the ready versions is reached, the server stops generating |

### 3. How the server works

- One conversion at a time, with minimum CPU and disk priority (`nice` and `ionice`)
- The server checks what to do **once a minute**, in the same loop as the session cleanup (`STARFLIX_TRANSCODE_CLEAN_INTERVAL`, 60 s by default; with `0`, that loop, and generation with it, stops ([Configuration](EN-Configuration)))
- Queue order: **1)** items from **Continue watching** and **My List**; **2)** next episodes of series in progress and series on My List; **3)** the rest, from newest to oldest
- A duplicate file (another item pointing to the same file) reuses the version that is already ready

The conversion is **interrupted immediately** when:

- someone starts a playback with **transcode** (the item goes back to the queue without using up an attempt)
- the schedule window ends
- the GB limit or the minimum free space is reached
- you click **Pause** on the Dashboard

### Failures and skipped items

Each item gets up to **3 attempts**. After the third failure, it is **skipped** and the reason appears on the Dashboard. HDR items without tone-map are also skipped. The Dashboard lists the last 100 skipped or failed items.

## Request the conversion manually

| Where | Action |
|-|-|
| **Library** menu | **Optimize library**: queues every item without a valid version |
| Menu of a **movie** or **series** | **Manage → Optimize this item** |

A manual request:

- goes **to the front** of the automatic queue
- **ignores** the schedule window and the device marking
- resets the item's previous skips and failures
- still respects **Pause**, the GB limit, the minimum free space and someone else's transcode

After the request, **N files were queued. Follow them on the Dashboard.** appears. If all of them already had a valid version, the message is **Nothing to convert: an optimized version already exists.**

## Follow along on the Dashboard

The **Optimized versions** card, on the Dashboard, shows:

- **versions ready**, space used (and the limit), the window and whether it is now inside or outside it
- **Converting:** the current item, the percentage, the estimated time left and whether it was a **manual request**
- **In queue:** the total and the first 10 items
- **Skipped** and **Failed:** items with the reason
- **Pause** and **Resume**
- **Delete all**

> [!NOTE]
> **Pause** only lasts until the service restarts; after a restart, generation goes back to normal.

## Remove versions

| Action | What it deletes |
|-|-|
| Movie or series menu: **Remove optimized version** | The item's version (file and record) and shows how many were removed |
| Dashboard card: **Delete all** | **All ready versions** and empties the manual requests; skipped and failed items stay, with the reason |

Versions of items that leave the library are deleted in the next scan. The originals are never touched.

> [!NOTE]
> Optimized versions are **not included** in the `.zip` backup (it keeps only `starflix.db` and `avatars/`). After restoring or moving, they are generated again ([Backup and Restore](EN-Backup-and-Restore)).

## Verification

- [ ] In **Devices**, at least one device is marked as **Must play without transcoding**
- [ ] In the **Optimized versions** card, the queue shows items or **Converting: …**
- [ ] `data/optimized/movie/<id>.mp4` (or `episode`) exists after the conversion
- [ ] Playing the item on the marked device uses direct play and the log shows `direct` ([Playback](EN-Playback#see-what-the-server-decided))

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| The queue is always empty | No device marked, or all of them play everything in direct play | Mark the device in **Devices**, or request **Optimize this item** |
| Nothing converts during the day | Outside the schedule window | Adjust **Optimize from** and **to**, or make a manual request |
| The conversion keeps stopping | Someone is transcoding, the GB limit was reached or the disk has less than the free minimum | Wait, raise the limit or free up space; check `STARFLIX_MIN_FREE_GB` |
| Item **Skipped** with an HDR reason | `ffmpeg` has no tone-map filter (`tonemapx` or `zscale`) | Install an `ffmpeg` with the filter ([Playback](EN-Playback#hdr-and-dolby-vision)) and request **Optimize this item** again |
| Item **Failed** or **Skipped** after 3 attempts | `ffmpeg` error or invalid output (see the reason on the card) | Fix the cause (corrupted file, full disk) and request **Optimize this item**, which resets the attempts |
| The version disappeared after replacing the file | The original changed size or date, so the version stopped being valid | Wait for the queue or request it again |
| The device still asks for transcode | The device does not accept `mp4` with H.264 and AAC, or you chose a quality, or an audio track that is not the first | See [Playback](EN-Playback) |
| A lot of space taken | Each version is a copy of the movie | Set an **Optimized versions limit** or use **Delete all** |

## Next steps

[Playback](EN-Playback) · [Pairing and Devices](EN-Pairing-and-Devices) · [Libraries](EN-Libraries) · [Performance and Tuning](EN-Performance-and-Tuning) · [Configuration](EN-Configuration)
