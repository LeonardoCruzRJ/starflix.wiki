Versão em português: [Agentes de Metadados](Agentes-de-Metadados)

Agents are external services that StarFlix queries to identify titles and fetch posters, synopses, cast, ratings and subtitles. Each one needs an **API key**, added in **Settings → Agents**, and takes effect as soon as you save, without restarting the server.

## The four agents

| Agent | Purpose | Required? | Where to get the key |
|-|-|-|-|
| **TMDB** | Identifies movies and series and provides posters, cast and the Home rows | **Yes**, to identify movies and series | https://www.themoviedb.org/settings/api |
| **TVDB** | Titles and synopses of series episodes | Recommended for series | https://thetvdb.com/api-information |
| **OMDB** | IMDb and Rotten Tomatoes ratings | Optional | https://www.omdbapi.com/apikey.aspx |
| **SubDL** | Downloads subtitles for movies and series | Optional | https://subdl.com/panel/api |

> [!IMPORTANT]
> Without the **TMDB** key, no movie or series is identified: items appear only with the title taken from the file name, with no cover or synopsis.

## Before you begin

- Sign in as an **administrator**
- Create an account on each service you want to use and generate the API key on the page listed above
- Have internet access on the server

## Add a key

1. Open **Settings → Agents**. The top shows how many agents are configured (for example, "2 of 4 configured").
2. On the agent you want, click **Add key**. The dialog has the **Get the** service **key** link.
3. Paste the key in the **API key** field.
4. Test the key in the dialog before saving (optional).
5. Click **Save**.

Once saved, the agent shows **Configured** with the key masked: eight asterisks and the last four characters. The full key never comes back to the screen.

| Detail | Rule |
|-|-|
| Format | 1 to 200 characters, **no spaces** |
| TMDB | Accepts the API key (v3) or the read access token (v4, which starts with `eyJ`) |
| Saving TMDB | Also starts, in the background, the download of the lists for the Home rows |

### Test the key

The test (in the dialog or with the **Test key** icon in the list) queries the service with the key you typed (without saving it) or, if the field is empty, with the key already saved. The result appears next to the agent:

| Result | Meaning |
|-|-|
| ✓ Valid | The service accepted the key |
| ✗ Invalid | The service rejected the key ("TMDB rejected the key.", and the equivalent for the others) |
| ? Unconfirmed | It could not be confirmed: no network, service down or query limit reached (for OMDB, the daily limit) |

### Change and remove

- **Change key:** paste the new one and save. For TVDB, the previous access is discarded immediately.
- **Remove key:** StarFlix asks for confirmation and stops using that service immediately.

> [!NOTE]
> A key removed on the screen **stays removed**, even if the same key is still in the `scripts/.env` of an old installation. See [Configuration](EN-Configuration).

## Agent language

The metadata language is **not chosen per agent or per library**: it follows the language the user picked in personal settings. When you change the language, StarFlix adjusts the three agents and rebuilds the metadata (cover, synopsis, title, genre, cast, seasons and episodes) of every item in every movie and series library. Fields you locked when editing the item stay as they are ([Languages](EN-Languages)).

| Interface language | TMDB | TVDB | SubDL |
|-|-|-|-|
| Portuguese (Brazil) | `pt-BR` | `por` | `BR_PT` |
| English (US) | `en-US` | `eng` | `EN` |
| Spanish | `es-ES` | `spa` | `ES` |
| Russian | `ru-RU` | `rus` | `RU` |
| French | `fr-FR` | `fra` | `FR` |
| German | `de-DE` | `deu` | `DE` |
| Italian | `it-IT` | `ita` | `IT` |
| Japanese | `ja-JP` | `jpn` | `JA` |
| Chinese | `zh-CN` | `zho` | `ZH` |
| Turkish | `tr-TR` | `tur` | `TR` |

The region of the TMDB lists follows the language (`pt-BR` uses `BR`).

## What each agent does

### TMDB

- Looks up each movie or series by the title and year in the file name ([File Naming](EN-File-Naming)) and downloads the details: synopsis, genres, cast and crew, content rating, posters, backdrops and logos
- When the synopsis does not exist in your language, uses the English version
- Feeds the **Home rows**: Now Playing in Theaters, Popular Movies and Top Rated Movies; Airing Today, On the Air, Popular Series and Top Rated Series; and Trending This Week. The lists are refreshed every 24 hours and matched against your library; a row with no item from the server does not appear

> [!NOTE]
> If the network drops or the key is rejected in the middle of a scan, identification stops and the pending items are tried again on the **next scan**. An item that TMDB did not find is marked as **no match** and is not searched again on its own: use **Fix Match…** on the item.

### TVDB

Fills in the **title and synopsis of episodes**. StarFlix finds the series on TVDB through the TMDB link and, without it, by name. If there is no episode translation in your language, it uses the original titles. Without the TVDB key, this step does not run.

### OMDB

Provides the IMDb rating and the Rotten Tomatoes percentage and, for series, the IMDb rating of each episode. Service failures are ignored and only leave the ratings blank. To show these ratings, the library must have **Ratings Source** set to IMDb or Rotten Tomatoes, an option that **only appears once the OMDB key is added** ([Libraries](EN-Libraries)).

### SubDL

Downloads subtitles for movies and series that have already been identified, when they are added and on every library scan. The server makes at most **1700 searches per day** (counted in UTC, across all scans) to respect the service quota. A manual scan retries, once, the subtitles that SubDL did not find before. More details in [Subtitles](EN-Subtitles).

## Choice per library

In each library, **Edit → Advanced** controls the use of agents ([Libraries](EN-Libraries)):

| Option | Effect |
|-|-|
| **Agent** | TMDB (default) or **None (file name only)** |
| **Allow matching explicit content** | Includes adult content in TMDB searches (off by default) |
| **Ratings Source** | TMDB, IMDb or Rotten Tomatoes |

## Verification

1. In **Settings → Agents**, confirm that the agent shows **Configured** and click **Test key**: the result should be **✓ Valid**.
2. In **Libraries**, run **Scan files**.
3. Open a movie or series: it should have a cover, synopsis and cast.

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| Items with only the file title, no cover | TMDB key missing, invalid, or library with the **None** agent | Add or fix the key and run **Scan files** |
| "TMDB rejected the key." (or TVDB, OMDB, SubDL) | Wrong key, copied with a space, or canceled | Generate or copy the key again on the service page |
| "Unconfirmed" when testing | No internet on the server, service down or daily limit | Test the server network and try again later |
| When saving: the key cannot contain spaces | Space in the middle of the key | Paste the key without spaces |
| Item with no match, even with a valid key | TMDB did not find the title | Adjust the name ([File Naming](EN-File-Naming)) or use **Fix Match…** |
| Episodes with no title or synopsis | TVDB key missing, or series not found on TVDB | Add the key and scan again |
| TMDB rows do not appear on Home | No TMDB key, or no item in your library is in the lists | Add the key; the first load takes a few moments |
| IMDb and Rotten Tomatoes do not appear in **Ratings Source** | The OMDB key is missing | Add it on this screen |
| No new subtitles | No SubDL key, daily limit reached, or items not yet identified | Add the key, identify the items and scan again the next day |
| Metadata in the wrong language | The metadata language is single and follows the last change made by any user | Change the language in personal settings ([Languages](EN-Languages)) |

## Next steps

[Users, Profiles and Access](EN-Users-Profiles-and-Access) · [Languages](EN-Languages) · [Subtitles](EN-Subtitles)
