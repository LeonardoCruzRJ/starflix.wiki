Versão em português: [Legendas](Legendas)

StarFlix shows **external** subtitles (`.srt` files next to the video) and **text** subtitles embedded in the file, picks the right subtitle by itself according to your preferences, downloads subtitles from SubDL and lets you adjust the delay and the style in the player. This page explains each part and what to do when a subtitle does not show up.

## Before you begin

- To **download** subtitles: a SubDL key set in **Settings → Agents** ([Metadata Agents](EN-Metadata-Agents))
- For automatic download, items must be **identified** (matched on TMDB); an item without a match gets no subtitle ([Libraries](EN-Libraries))
- For embedded subtitles, `ffmpeg` installed on the server ([Requirements](EN-Requirements))
- To download subtitles, the video folder must accept writes from the service

## Which subtitles StarFlix recognizes

| Type | What it is | Note |
|-|-|-|
| **External** | `.srt` file in the same folder as the video | `.srt` only; other external formats (`.ass`, `.sub`) do not show up |
| **Embedded (text)** | Subtitle track inside the `mkv`/`mp4` in `subrip`, `srt`, `ass`, `ssa`, `mov_text`, `webvtt` or `text` | Extracted by `ffmpeg` the first time you choose it |
| **Embedded (image)** | Tracks such as PGS and VobSub | **Do not show up**: an image cannot be converted to text |

StarFlix converts everything to WebVTT. The conversion is kept in `data/subs` (`ext_*.vtt` and `emb_*.vtt` files); the ones older than **30 days** are deleted by the periodic cleanup and rebuilt when needed. `.srt` files in UTF-8, Windows-1252 (`cp1252`) or Latin-1 are read without any configuration.

### How to name an external subtitle

The name must start **exactly** with the video name (without the extension). After it, language and type tags can follow, separated by a dot, underscore, space or hyphen:

```text
Filmes/
├── Matrix (1999).mkv
├── Matrix (1999).srt
├── Matrix (1999).pt-BR.srt
├── Matrix (1999).en.srt
└── Matrix (1999).en.forced.srt
```

The accepted tags are language codes (`pt`, `por`, `en`, `pt-BR`), language names (`english`, `portugues`, `brazilian`) and the words `forced`, `sdh`, `cc`, `hi` and `default`.

> [!NOTE]
> If anything is left in the name that is not a language or type tag, the file is ignored. That is why `Toy Story 2.srt` is not a subtitle for `Toy Story`, and the subtitle for `S01E1` is not used for `S01E10`.

The text the menu shows after **Ext ·** is that tag (for example, `Ext · pt-BR`); with no tag, it shows the file name.

## Choose the subtitle in the player (website)

1. Open a movie or episode and tap the screen to show the controls.
2. Open the player **settings**.
3. Under **Subtitles**, choose **Off**, an **Ext ·** subtitle or an embedded track (the track name appears in uppercase).

The subtitle is drawn by the player itself, so the delay and the style apply to any subtitle, external or embedded.

## Adjust the delay

When the subtitle shows up too early or too late, use **Subtitle delay** in the player settings:

| Action | Effect |
|-|-|
| **+** button or **H** key | **Delays** the subtitle by 0.1 s (positive value = the subtitle appears later) |
| **−** button or **G** key | **Advances** the subtitle by 0.1 s |
| Hold the button or the key | Changes 0.5 s at a time |
| **Reset** | Goes back to 0 |

- The limit is **±300 seconds**, in steps of 0.1 s
- A subtitle must be active; without one the player warns **Turn on a subtitle to adjust the delay**
- The delay is saved **per video and per subtitle** and applies to **all profiles**; when you reset it, the record is deleted
- The adjustment does not change the `.srt` file

## Subtitle style

In **Subtitle style…**, in the player settings, each profile chooses:

| Option | Values (default in bold) |
|-|-|
| **Size** | Small, **Medium**, Large, Extra large |
| **Color** | **White**, Yellow, Cyan, Green |
| **Background** | None, **Shadow**, Translucent box |
| **Height** | Low, **Medium**, High |

The choice is saved to the profile immediately. The same fields are in **Account → Settings** and also apply to the [Android apps](EN-Android-Apps), which load the profile style when the player opens.

## Automatic subtitle choice

In **Account → Settings → Audio and subtitle options** you tell StarFlix how to choose tracks when playback starts:

| Option | What it does |
|-|-|
| **Automatically select audio and subtitle tracks** | Turns everything below on or off. When off, the player chooses nothing and the subtitle starts off |
| **Preferred audio language** | Chooses the audio track in that language, if it exists |
| **Preferred subtitle language** | Language of the subtitle to choose |
| **Automatically select subtitle mode** | **Manually selected**, **Off**, **Forced only** or **With foreign-language audio** |
| **Search for subtitles for the deaf and hard of hearing (SDH)** | Prefer **standard** (default) or **SDH** subtitles |
| **Search for forced subtitles** | Prefer **non-forced** (default) or **forced** subtitles |

How each mode works:

- **Manually selected:** turns on the best subtitle in the preferred language, if there is one; with no preferred language, it turns on none
- **Off:** no subtitle is turned on
- **Forced only:** turns on a forced subtitle, preferably in the chosen language
- **With foreign-language audio:** turns on a **full** subtitle in the preferred language (Portuguese, if none was chosen) only when the audio being played is in **another** language

Among several subtitles in the same language, the ones that match your forced and SDH preferences win. StarFlix recognizes forced and SDH by the subtitle **name** (`forced`, `forçada`, `sdh`, `hi`, `deficientes`). Recognized languages: Portuguese, English, Spanish, French, German, Italian, Japanese, Korean, Chinese and Russian.

> [!NOTE]
> The account setting only applies with automatic selection on **and** when the item has no preference of its own. An audio/subtitle preference set when editing the movie, the series or the season (**Edit → Advanced**) wins over the account one, and the season's wins over the series'. The language and subtitle chosen on the item's detail page are also used when playing.

## Download subtitles from SubDL automatically

With the SubDL key set, StarFlix downloads subtitles without you asking:

- as soon as an item finishes being identified
- in the **Downloading subtitles** step of every library scan, including the periodic one and the one for a new library

Download rules:

| Rule | Detail |
|-|-|
| **Language** | The server interface language ([Languages](EN-Languages)); the code table is in [Metadata Agents](EN-Metadata-Agents#agent-language) |
| **Where it saves** | Next to the video, as `<video name>.<language>.srt` (for example, `Matrix (1999).pt-BR.srt`) |
| **How many** | **One** subtitle per movie or episode |
| **Forced subtitle** | Also downloads `<name>.<language>.forced.srt`, only when the file has **audio in the configured language** (a dubbed movie) and SubDL has a forced one |
| **Already has a subtitle?** | Nothing is downloaded if the video already has a subtitle in the language: a file next to it (even without a language tag) or an embedded text track |
| **Episodes** | Only subtitles for the episode or season packs that contain it; the right file is extracted from the pack |
| **Choice** | Candidates are sorted by similarity to the title, the year or `SxxExx`; StarFlix tries up to 3 |

### Attempts and limits

- Each file is tried **once** in the automatic scan. **Scan files** (manual) tries again what is still missing, as long as the previous attempt is more than **7 days** old, once per scan ([Libraries](EN-Libraries))
- Per scan: up to **500 searches** and **150 downloads**
- Per day (counted in UTC): up to **1700 searches**, adding up all scans and manual searches
- If SubDL says the quota ran out, searches stay blocked until the day (UTC) rolls over
- A network, quota or key error **ends the step** without marking the item as tried; what was missing is left for the next scan
- Subtitle files larger than 3 MB (or packs larger than 8 MB) are refused

## Search for a subtitle manually

When the automatic one did not find any, or found a bad one, you choose the subtitle from a list.

**On the website** (administrators only):

1. In the player, open the **settings**.
2. Click **Search subtitles…**.
3. Choose the **Language** (any of the 11 from SubDL, not only the interface one).
4. Click the subtitle you want.

The window shows up to 40 results with the release name, the author, the number of downloads and the **SDH**, **Forced** and **season pack** tags. When you click, StarFlix downloads it, saves it next to the video (replacing the one with the same name) and **turns the subtitle on**.

Also in the window:

- **Searches today: N/1700** shows the day's budget
- The result is cached for **24 hours**; **Search again** repeats the query
- **Remove \<file\>** deletes a subtitle downloaded by StarFlix (`<name>.<language>[.forced].srt`) and its saved delay. Subtitles you put there by hand cannot be removed from here. Only administrators remove

> [!NOTE]
> A removed subtitle is not downloaded again by the automatic search. A manual **Scan files** can download it again after 7 days.

**In the Android app:** open **Subtitles** in the player and choose **Find Subtitles**. On the phone there is a language selector; the list shows the release, the author and the forced and pack tags, and the **Search again** option.

## Subtitles in the Android apps

- The player lists **Off**, the external subtitles and the embedded text ones
- The **style** (size, color, background and height) comes from the profile
- The app has **no** delay adjustment and no automatic choice from the account preferences: you choose the subtitle in the player
- On the TV, the choice is in the icons of the player's top bar ([TV App](EN-TV-App)); on the phone, in the subtitles button ([Phone App](EN-Phone-App))

## Verification

- [ ] An `.srt` with the right name next to the video shows up as **Ext ·** under **Subtitles**
- [ ] The subtitle you turn on appears on screen and follows the speech
- [ ] **H** and **G** shift the subtitle and the value appears in **Subtitle delay**
- [ ] Changing the **Subtitle style** changes the subtitle immediately
- [ ] With the SubDL key, **Scan files** writes a `<name>.<language>.srt` next to a movie without a subtitle
- [ ] **Search subtitles…** lists results and turns on the one you choose

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| The `.srt` does not show up in the player | The name does not start with the exact video name, or text that is neither a language nor a type tag is left over | Rename it: `<video name>.<language>.srt` |
| The embedded subtitle does not show up | **Image** track (PGS, VobSub) | Use an external subtitle or one from SubDL |
| Wrong accented characters | File in an encoding other than UTF-8, Windows-1252 or Latin-1 | Save the `.srt` as UTF-8 |
| Subtitle early or late | Subtitle version from another release | Adjust the **Subtitle delay** or look for another version |
| Strange text such as `{\an8}` | Position tag from an old subtitle | StarFlix already removes these tags; reload the player. If it persists, change the subtitle |
| No subtitle downloaded | No SubDL key, item without a match, daily limit reached, or a subtitle in the language already existed | Set the key, fix the match, wait for the day (UTC) to roll over |
| **Set the SubDL key in Settings → Agents.** | Manual search without a key | Set the key ([Metadata Agents](EN-Metadata-Agents)) |
| **Item has no match: fix the match before searching for subtitles.** | The item was not identified | Fix the item's match ([Libraries](EN-Libraries)) |
| **No permission to write to the video folder.** | The folder does not accept writes from the service | Give the folder write permission; the log shows `legenda: sem permissão para gravar` |
| **Result expired** when choosing a subtitle | The result list is more than 24 hours old or was lost | Click **Search again** |
| The **Search subtitles…** button does not show up | You are not an administrator | Ask an administrator, or use the app |
| The subtitle does not turn on by itself | Automatic selection off, **Off** mode, or no subtitle in the preferred language | Adjust in **Account → Settings** |
| A wrong subtitle was downloaded | SubDL picked the wrong version | **Search subtitles…**, choose another (it replaces the current one), or **Remove** |

## Next steps

[Playback](EN-Playback) · [Metadata Agents](EN-Metadata-Agents) · [Languages](EN-Languages) · [Libraries](EN-Libraries) · [Skip Intro and Credits](EN-Skip-Intro-and-Credits) · [Shortcuts and Remote Control](EN-Shortcuts-and-Remote-Control)
