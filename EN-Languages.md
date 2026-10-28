Versão em português: [Idiomas](Idiomas)

StarFlix speaks 10 languages. Each profile chooses the **interface** language; the language of the **metadata** (titles, synopses, covers, cast) and of downloaded subtitles follows the language chosen last and applies to the **whole server**.

## Before you begin

- Any user can change the language; you do not need to be an administrator
- For the metadata to change, the keys for the [Metadata Agents](EN-Metadata-Agents) must be added
- Change the language **while signed in**: without signing in, only the interface changes, and the metadata stays as it is

## Available languages

| Language | Code |
|-|-|
| Português (Brasil) | `pt-BR` (source language, the final default) |
| English | `en-US` |
| Español | `es-ES` |
| Русский | `ru-RU` |
| Français | `fr-FR` |
| Deutsch | `de-DE` |
| Italiano | `it-IT` |
| 日本語 | `ja-JP` |
| 简体中文 | `zh-CN` |
| Türkçe | `tr-TR` |

> [!NOTE]
> The translations were done by AI and may contain errors. To fix a text or review a language, see [Translating StarFlix](EN-Translating-StarFlix).

## How StarFlix chooses the language

The first item in the list that exists wins:

1. Language saved on the **profile** in use
2. Language saved on the **account**
3. The browser's `sf_lang` cookie (valid for 1 year)
4. Browser language (`Accept-Language`), for example `pt`, `en-GB` or `ja`; any variant becomes the supported language of the same tongue
5. `pt-BR`

There is no server default language. The `/setup` and `/login` screens have no profile or account, so they follow the cookie or the browser language.

If a text is missing from the translation, StarFlix uses English and, failing that, Portuguese.

## Change the language

1. Open **Personal Settings → Settings**.
2. Under **Preferred language**, choose the language.

The interface changes immediately, without leaving the page. The choice is stored on the **profile** in use and in the browser cookie; each profile in the account can have its own.

## What changes beyond the interface

When you change the language **while signed in**, the server also:

| Item | What happens |
|-|-|
| Agents | TMDB, TVDB and SubDL switch to the new language ([code table](EN-Metadata-Agents#agent-language)) |
| Metadata | New scan of the **Movies** and **Series** libraries: title, synopsis, genre, cover, cast, seasons and episodes |
| Home | The TMDB lists switch to the language and region of the new language (`pt-BR` uses `BR`) |
| Subtitles | New SubDL searches use the new language |
| Biographies | Artist biographies already saved are rebuilt on the next visit to the page |

What does **not** change:

- **Other Videos** libraries (they have no metadata)
- **Locked fields** and manual episode edits
- Your preferred **audio and subtitle** languages in the player, which are separate settings ([Subtitles](EN-Subtitles))

> [!IMPORTANT]
> The metadata language is **one for the whole server**. If one person switches to English and another switches back to Portuguese, the last change wins and everyone's titles change again. In a household with different languages, agree on one language for the metadata; the interface stays individual.

### How long it takes

- The scan runs in the background; during it, some items still appear in the old language
- If a scan is already in progress, the new one starts when it finishes
- StarFlix **keeps** the metadata of every language used (`meta_cache` table, covers in `data/posters/_lang/<language>/`). Going back to a language already used reuses what is stored and only fetches what was never fetched in it
- When the synopsis does not exist in the language, the English version is used

> [!TIP]
> Covers stored per language take up disk space in `data/posters/_lang/`. The [backup](EN-Backup-and-Restore) does not include this folder.

## Formats

Dates, times, numbers and plurals follow the active language:

| Format | `pt-BR` | `en-US` |
|-|-|-|
| Long date | 4 de junho de 2026 | June 4, 2026 |
| Date and time | 26/10/2026 14:30 | 10/26/2026 14:30 |

Server error messages also arrive in the person's language.

## Android apps

- **Inside the app**, the StarFlix screens are the website's and follow the language of the **profile** in use
- **Native texts** (connection, pairing, player) exist in the same 10 languages and follow the Android language; from Android 13, the app language can also be chosen in **Android Settings → Apps → StarFlix → Language**

See [Android Apps](EN-Android-Apps).

## Verification

- [ ] When you change the language, the menu texts change without reloading the page
- [ ] In another browser, `/login` opens in the browser language
- [ ] After a few minutes, titles and synopses in the movie and series libraries are in the new language
- [ ] Going back to the previous language is faster than the first change

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| Interface in a different language than expected | The profile in use has another language saved | Change it in **Personal Settings → Settings** with that profile |
| `/login` in the wrong language | With no profile or account, the cookie or browser language applies | Sign in and change the language, or adjust the browser language |
| Titles and synopses did not change | Change made without signing in, or scan still in progress | Change while signed in and wait for the scan to finish |
| Items remain in the old language | Locked fields or manual edit | Unlock the field on the item ([Libraries](EN-Libraries)) |
| Synopsis in English | TMDB has no translation in your language | Expected; StarFlix uses English |
| Metadata changed language on its own | Someone else changed the language | The metadata language belongs to the server; agree on one language |
| Synopsis and title in mixed languages | Incomplete scan | Run **Scan files** on the library |

## Next steps

[Metadata Agents](EN-Metadata-Agents) · [Subtitles](EN-Subtitles) · [Customization](EN-Customization) · [Translating StarFlix](EN-Translating-StarFlix)
