Versão em português: [Pular Abertura e Créditos](Pular-Abertura-e-Créditos)

StarFlix shows the **Skip intro** button during an episode's intro and the **Next episode** card when the credits start. The markers come from the file's chapters, from automatic detection or from manual marking. This page explains where they come from, how to adjust the behavior and how to fix them.

## Before you begin

- It only applies to **episodes** in **Series** libraries; movies have no markers
- For **automatic detection**: `fpcalc` (package `libchromaprint-tools`) or an `ffmpeg` with the `chromaprint` muxer ([Requirements](EN-Requirements)). For the credits, `ffmpeg`
- To mark by hand or fix: an **administrator** account

## How StarFlix finds the markers

Each episode can have an **intro** marker (start and end) and a **credits** marker (start). When there is more than one source, the one on top wins:

| Order | Source | How it works |
|-|-|-|
| 1 | **Manual** | You mark it in the player or in the episode edit window. No detection overwrites it |
| 2 | **Chapters** | The file has chapters named like an intro or credits |
| 3 | **Automatic** | The server compares the episodes' audio (intro) and looks for a black screen (credits) |

### File chapters

StarFlix reads the chapters that `ffprobe` finds and recognizes them by name:

| Marker | Recognized names (uppercase and lowercase do not matter) | Extra rule |
|-|-|-|
| **Intro** | `intro`, `introduction`, `introdução`, `opening`, `abertura`, `op` | The chapter lasts from 5 to 240 seconds |
| **Credits** | `credits`, `créditos`, `ending`, `encerramento`, `end credits`, `ed` | The chapter starts after the middle of the episode |

If the chapters change, the chapter marker is updated; a manual marker is never changed.

### Automatic detection

In **Series** libraries, the **Detecting intros** step of the scan does the following, **per season**:

- **Intro:** generates an audio fingerprint of the **first 10 minutes** of each episode and looks for an **identical** stretch between neighboring episodes. The stretch must last from **15 to 120 seconds**. If an episode has no match among its neighbors (for example, the season has a single file), it is compared with up to 2 episodes from other seasons of the series
- **Credits:** looks for the **last black-screen stretch** (from 0.8 s) in the final part of the episode, in videos of at least 5 minutes. It has low confidence, so the result can be wrong

Detection runs with minimum CPU and disk priority (`nice` and `ionice`) so it does not disturb the server. Each season is only redone when **its number of files changes**.

To turn it on or off, open the library in **Edit → Advanced** and use **Detect intros and credits** (on by default) ([Libraries](EN-Libraries)).

> [!NOTE]
> Without `fpcalc` or an `ffmpeg` with `chromaprint`, the Dashboard warns that automatic **intro** detection is off and only chapters and manual marking apply.

## Skip the intro in the player

When the playback enters the intro window, the **Skip intro** button appears and takes you to its end. The behavior depends on your preference in **Account → Settings → Skip intro** ([Users, Profiles and Access](EN-Users-Profiles-and-Access)):

| **When reaching the intro of an episode** | Effect |
|-|-|
| **Ask** (default) | Shows the button for 8 seconds; on the website, the **S** key also skips |
| **Always skip** | Jumps by itself to the end of the intro and shows **Intro skipped** |
| **Never** | Shows no button and does not skip |

If you go back into the intro window, the button appears again. The preference belongs to the **profile**.

## Next episode

When the credits start, the **Next episode** card appears. The **Play the next episode automatically** option (**Yes, with a countdown** or **No, just show the button**) sets what happens:

- **Yes** (default): a **10-second** countdown and the switch is automatic. The countdown **waits** if the video is paused and you can **cancel** it
- **No:** the card only shows the button; the next episode only starts if you click it

The card does not appear if there is no next episode, nor when a **playback queue** is active (the queue takes priority). When the episode ends with the option set to **No** and a credits marker, the player goes back to the series page instead of playing the next one.

### Episode without a credits marker

Without a credits marker, StarFlix assumes they start **45 seconds before the end** (or at **90%** of the duration, whichever is later) in episodes of **5 minutes or more**. Shorter videos get no card.

## Mark or fix by hand (administrator)

**In the player:**

1. Open the episode and, in the **settings**, go to **Mark intro/credits**.
2. Choose **Intro** or **Credits** from the list.
3. Get to the start and click **Start here**.
4. Get to the end and click **End here**.

The marker is saved when you mark the end; the end must be **after** the start and cannot go past the episode's duration. **Remove** deletes the marker.

**In the episode edit window:** in **Edit → Info**, the **Markers** section has the **Start (m:ss)** and **End (m:ss)** fields (or seconds) for the intro and for the credits, with **Save** and **Remove**.

### Apply to the whole season

If the intro is always at the same point, mark one episode and use **Apply to season**:

1. In the **Markers** section, fill in the marker and save.
2. If the episodes start at different times, type an offset in **Shift (s)** (for example, `-5`; maximum of ±600 seconds).
3. Click **Apply** and confirm.

The marker is copied to the **other episodes of the season** and **replaces** the ones that already exist, manual ones included. The message shows how many episodes it was applied to.

## In the Android apps

- The **Skip intro** button and the **Next Episode** card appear in the bottom right corner and follow the **profile** preference (Ask, Always skip, Never)
- The 10-second countdown also waits while the video is paused. To interrupt it, use **Back** on the TV or **Cancel** on the phone
- The apps use the same markers and the same rule of the final 45 seconds
- The app does **not** let you mark the intro or credits; do that on the website

## Verification

- [ ] In **Edit → Info** of an episode, the **Markers** section shows the intro (or you create it)
- [ ] In the player, when the intro is reached, **Skip intro** appears and clicking it goes to its end
- [ ] Near the end of the episode, the **Next episode** card appears with the countdown
- [ ] With **Always skip**, the intro is skipped without clicking

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| No **Skip intro** button | No marker (detection found none), preference set to **Never**, or the item is a movie | Mark the intro by hand and check **Account → Settings → Skip intro** |
| Automatic detection does not work | No `fpcalc` or `ffmpeg` with `chromaprint`, or the **Detect intros and credits** option is off | `sudo apt install -y libchromaprint-tools` and scan the library; check **Edit → Advanced** |
| The intro was not found in an episode | The episode has no audio stretch identical to its neighbors' (15 to 120 s), or the season has few files | Mark by hand and use **Apply to season** |
| The marker is a bit off | Automatic detection (credits have low confidence) | Fix it by hand: the manual marker takes over |
| The season was not analyzed again | Detection only redoes the season when the number of files changes | Mark by hand, or add/remove a file and scan |
| The **Next episode** card does not appear | Last episode, active playback queue, or a video under 5 min without a credits marker | Mark the credits by hand or clear the queue |
| The next episode starts by itself and I do not want that | **Play the next episode automatically** set to **Yes** | Switch to **No, just show the button** |
| **Apply to season** erased good markers | The action replaces the markers of the other episodes | Mark the affected episodes again |

## Next steps

[Playback](EN-Playback) · [Subtitles](EN-Subtitles) · [Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails) · [Libraries](EN-Libraries) · [TV App](EN-TV-App) · [Shortcuts and Remote Control](EN-Shortcuts-and-Remote-Control)
