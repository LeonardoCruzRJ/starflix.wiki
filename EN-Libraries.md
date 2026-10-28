Versão em português: [Bibliotecas](Bibliotecas)

A library is a set of server folders that StarFlix scans and organizes as movies, series or loose videos. Create, edit, scan and delete libraries in **Settings → Libraries**.

## Before you begin

- Sign in as an **administrator**
- Have the media folders **on the server itself** (a local disk or an already mounted share, such as `/mnt/filmes`). StarFlix reads the server's disk; it does not read the computer you open the browser on
- Name files and folders according to [File Naming](EN-File-Naming)
- Add the keys for the [Metadata Agents](EN-Metadata-Agents) to fetch covers and information for movies and series

## Library types

| Type | What for | How it identifies |
|-|-|-|
| **Movies** | One file per movie | Title and year in the file name (`Título (Ano)`), with a lookup in the metadata agent |
| **Series** | Series with seasons and episodes | `Série/Temporada 01/Série S01E01`, with a lookup in the agent |
| **Other Videos** | Home videos, courses, clips | No identification and no metadata: each file, **including in subfolders**, becomes an item with the file name as its title; the thumbnail is a frame from the video |

> [!IMPORTANT]
> The **type** cannot be changed after the library is created. To switch from Movies to Series, create another library.

## Create a library

1. Open **Settings → Libraries** and click **Add library**.
2. Under **Select the type**, choose Movies, Series or Other Videos.
3. Under **Add folders**, click **Browse for Media Folder**, navigate to the folder and confirm. Repeat for each folder.
4. Under **General**, give the library a **Name** (up to 100 characters).
5. Under **Advanced**, adjust the [options](#advanced-options) or leave the defaults.
6. Click **Add Library**.

StarFlix starts scanning the library right away.

### Folder rules

- The folder must **exist on the server**
- A folder **cannot be in two libraries**, nor inside (or on top of) another library's folder. The comparison follows symbolic links, so shortcuts to the same place count as a duplicate
- Within the same library, a folder also cannot repeat or contain one that was already added
- The library needs **at least one folder**
- The first folder in the list is the main one; the others complement the library

The folder browser lists only visible folders (no leading dot) and offers shortcuts to `/`, to the service user's home folder and to the subfolders of `/mnt` and `/media`.

## What the scan finds

| Rule | Behavior |
|-|-|
| Accepted extensions | `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.m4v`, `.wmv`, `.ts`, `.flv`, `.mpg`, `.mpeg` |
| Hidden | Files and folders starting with `.` are ignored |
| Subfolders | Walked entirely; symbolic links are followed |
| Extras | In Movies and Series, it ignores the folders `extras`, `featurettes`, `sample`, `samples`, `trailers`, `behind the scenes`, `deleted scenes`, `interviews`, `scenes`, `shorts` and `other`, and files ending in `sample` or `trailer` |
| Other Videos | Does not ignore extras folders or `sample`/`trailer` files |

A scan goes through these steps, in this order (Other Videos skips identification):

1. Check for missing files
2. Look for new files
3. Process the items and analyze the files with ffprobe
4. Identify movies or series in the metadata agent

Only **one scan runs at a time**. If you ask for another during a scan, StarFlix refuses with the message "The library is being scanned. Wait for it to finish."

## Automatic and manual scans

- **Automatic:** when the service starts and then every `STARFLIX_SCAN_INTERVAL` (default: 1 hour; see [Configuration](EN-Configuration))
- **Manual:** with the **Scan files** button on the Libraries screen (all libraries) or from each library's ⋮ menu

A manual scan also retries, once, the subtitles that SubDL did not find before.

### Library ⋮ menu

| Action | What it does |
|-|-|
| **Analyze** | Scans the library (new files and file analysis with ffprobe) |
| **Scan library files** | Looks for new files and fills in what is missing. An item that already has a cover and complete data is not touched |
| **Refresh All Info** | Redoes the matching of all items in the agent. Fields you locked while editing an item stay as they are |
| **Empty Trash** | Removes from StarFlix the items whose file disappeared from the disk |
| **Generate thumbnails** | Generates the progress bar thumbnails, even with the option off ([Seek Bar Thumbnails](EN-Seek-Bar-Thumbnails)) |
| **Optimize library** | Queues the items without a valid optimized version ([Optimized Versions](EN-Optimized-Versions)) |
| **Pin / Unpin** | Shows or hides the library in **your** sidebar. It is each user's choice; an unpinned library stays on Home, in search and reachable by its address |

### Files that disappeared

Every scan starts by removing from StarFlix the items whose files no longer exist. The files themselves are never deleted. There is a safeguard for unmounted disks: if no folder of the library is available (it does not exist or has no videos at all), **nothing is removed**. With several folders, the items of an unavailable folder stay, and only those of available folders are cleaned.

> [!TIP]
> For media on a network share or an external disk, mount the disk before the service starts. That way the scan sees the folders as available from the first pass.

## Advanced options

They apply to each library and live under **Edit → Advanced**.

| Option | Default | Effect |
|-|-|-|
| **Visibility** | Include in Home and global search | There are also **Exclude from Home** and **Exclude from Home and global search** |
| **Agent** | TMDB | Source of the metadata. **None** uses only the file name |
| **Certification Country** | Brazil | Country of the content rating. Options: Brazil, United States, United Kingdom, Portugal, Spain, France, Germany, Italy, Japan, Canada, Australia and Mexico |
| **Use original titles** | Off | Shows the original title instead of the translated one |
| **Prefer artwork based on the library language** | On | Uses the poster and logo in the configured language when they exist |
| **Use local assets** | On | `poster.jpg`, `folder.jpg` and `cover.jpg` (and, in movies and series, `fanart.jpg` and `backdrop.jpg`) in the item's folder take priority over downloaded artwork |
| **Allow matching explicit content** | Off | Includes adult content in metadata searches |
| **Detect intros and credits** | On | Compares the audio of the episodes to find the intro and looks for the black screen of the credits ([Skip Intro and Credits](EN-Skip-Intro-and-Credits)) |
| **Ratings Source** | TMDB | Rating shown on the item page. IMDb and Rotten Tomatoes require the **OMDb** key |
| **Collections** | Default | **Hide collection items in the Library tab** or **Show the collection and the items** ([Collections and Lists](EN-Collections-and-Lists)) |
| **Enable preview thumbnails** | On | Generates each video's thumbnail from a frame of the file |
| **Generate progress bar thumbnails** | Off | Generates, during the scan, the frames that appear when you hover over the player bar. Uses CPU and disk |

> [!NOTE]
> Changing the **Certification Country** makes the next scan redo the library's metadata. Changing the **artwork by language** preference redoes only the artwork. Locked fields and episode edits are kept.

The metadata language is not chosen per library: it follows the language a user chose last and applies to the whole server ([Languages](EN-Languages)).

### Merge recently added items

On the Libraries screen, the **Merge Recently Added Items** option combines, on Home, the recent items of the same media type into a single row, instead of one per library. It is a server setting (off by default).

## Editing folders and deleting

> [!WARNING]
> **Removing a folder** from a library deletes its items from StarFlix, along with the covers and viewing progress of those items. The files on disk stay. The items of the other folders keep their progress.

> [!WARNING]
> **Deleting the library** removes its items, covers and associated progress from StarFlix, and **cannot be undone**. The media on disk is not affected. The screen requires you to confirm by ticking the box with the library's name.

## Who sees each library

The administrator sees all libraries. The other users only see the ones the administrator granted ([Users, Profiles and Access](EN-Users-Profiles-and-Access)).

## Verification

Follow the scan in the log:

```bash
journalctl -u starflix -f
```

When it finishes, open the library in the side menu: the items appear with cover and title. In **Edit**, the **Last updated** line shows when the last scan was.

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| "Folder not found on the server." | The path does not exist on the server or is wrong | Check the path on the server (`ls`) and use the folder browser |
| "That folder is already used by another library." or "That folder is inside another library (or contains one)." | The folder repeats or nests with another library | Use separate folders, without overlap |
| Library empty after the scan | Unaccepted extension, files in an extras folder, or a folder without read permission | Check the extensions and folder names; see the log |
| Movie with the wrong title or cover | File name does not follow the pattern | Rename according to [File Naming](EN-File-Naming) and run **Scan files** |
| Items disappeared after a scan | Files deleted or moved from the disk | Restore the files and scan again; the items reappear in the scan |
| Items did **not** disappear, even though the files were deleted | Unmounted disk: the safeguard prevents cleanup | Mount the disk or use **Empty Trash** afterwards |
| "The library is being scanned. Wait for it to finish." | A scan is already in progress | Wait for it to finish |
| IMDb or Rotten Tomatoes do not appear as a rating option | The OMDb key is missing | Add it in **Settings → Agents** |
| I cannot change the library type | The type is fixed | Create a new library |
| Media on a network share does not appear | The share was not mounted when the scan ran | Mount it first and scan again |

## Next steps

[File Naming](EN-File-Naming) · [Metadata Agents](EN-Metadata-Agents) · [Users, Profiles and Access](EN-Users-Profiles-and-Access)
