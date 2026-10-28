Versão em português: [Nomes de Arquivos](Nomes-de-Arquivos)

StarFlix identifies movies and episodes **by the names of files and folders**. Following the pattern on this page is what makes the search in the metadata agents find the right title, with cover and synopsis.

## Summary

| Library type | Recommended pattern |
|-|-|
| **Movies** | `Título (Ano).mkv` |
| **Series** | `Série (Ano)/Temporada 01/Série S01E01.mkv` |
| **Other Videos** | Any name: the title is the file name without the extension |

> [!NOTE]
> Common release names (`Filme.2014.1080p.BluRay.x264.mkv`) also work. The `Título (Ano)` form is the safest because it does not depend on StarFlix guessing where the title ends.

## Movies

### Folder structure

You can have one folder per movie or all the files together. Subfolders are walked entirely.

```text
Filmes/
├── Matrix (1999).mkv
├── O Poderoso Chefão (1972)/
│   └── O Poderoso Chefão (1972).mkv
└── Interestelar.2014.1080p.WEB-DL.mkv
```

### How StarFlix reads the name

1. **The title comes from the file name** (without the extension). Dots and underscores become spaces.
2. **The year** is the last year in parentheses or square brackets (`(1999)`, `[2001]`). Without them, the last standalone year counts, separated by a space, dot, hyphen or underscore, with text before it.
3. **Future years do not count as a year.** Only years from 1900 up to the year after the current one are accepted, so `Blade Runner 2049` keeps the `2049` in the title.
4. **Release tags cut the title**, as long as there is text before them: `2160p`, `1080p`, `1080i`, `720p`, `576p`, `480p`, `BluRay`, `BDRip`, `BRRip`, `BDRemux`, `WEB-DL`, `WEBRip`, `HDTV`, `DVDRip`, `HDRip`, `x264`, `x265`, `h264`, `h265`, `HEVC`, `XviD`, `DivX`, `UHD`, `Remux`, `4K`, `HDR10`, `HDR`, `DV`, `IMAX`, `Proper`, `Repack`, `AMZN` and `NF`.
5. **With no year in the file**, StarFlix looks at the name of the file's **folder**: if it has a year, that year is used. The title still comes from the file.

| File | Title | Year |
|-|-|-|
| `Matrix (1999).mkv` | Matrix | 1999 |
| `Amelie [2001].mp4` | Amelie | 2001 |
| `Interestelar.2014.WEB-DL.mkv` | Interestelar | 2014 |
| `Spider-Man 2002 1080p.mkv` | Spider-Man | 2002 |
| `Blade.Runner.2049.2017.1080p.BluRay.x264.mkv` | Blade Runner 2049 | 2017 |
| `Blade Runner 2049.mkv` | Blade Runner 2049 | no year |
| `Matrix (1999)/Matrix.mkv` | Matrix | 1999 (from the folder) |
| `Filme.Sem.Ano.mkv` | Filme Sem Ano | no year |

> [!TIP]
> The year keeps TMDB from picking a movie with the same title. When the movie has remakes, always include the year.

### Identification on TMDB

StarFlix searches by title and year and uses the **first result**. If there is no result with the year, it tries again **without the year**. With no result at all, the item is left **unmatched** and shows only the file's title.

To fix a wrong or unmatched item, use **Fix Match…** in the item's menu. Renaming or moving the file makes StarFlix treat it as a new item, identified again on the next scan.

### Duplicate files

Files of the **same movie** (same TMDB code; if unmatched, same title and year) become **a single item**. The extra files are recorded as duplicates, do not reappear at every scan, and the viewing progress, My List, collections and playlists merge into the item that remained.

## Series

### Folder structure

```text
Séries/
├── Breaking Bad (2008)/
│   ├── Temporada 01/
│   │   ├── Breaking Bad S01E01.mkv
│   │   └── Breaking Bad S01E02.mkv
│   └── Temporada 02/
│       └── Breaking Bad S02E01.mkv
└── Friends/
    └── Season 1/
        └── Friends S01E01-E02.mkv
```

### Episode number

The file **must** have the season and episode number. Files without it are ignored.

| Format | Example | Result |
|-|-|-|
| `SxxEyy` (S with 1 to 2 digits, E with 1 to 3) | `Show S01E05.mkv` | Season 1, episode 5 |
| `SxxEyy` with a separator | `Show S01 E02.mkv`, `Show.S01.E02.mkv` | Season 1, episode 2 |
| `NxNN` (1 to 2 digits, `x`, 2 to 3 digits) | `Dark - 2x03.mkv` | Season 2, episode 3 |
| Multiple episodes | `Friends S01E03E04.mkv` | Episodes 3 and 4 |
| Range | `Friends S01E01-E02.mkv`, `Show S01E05-07.mkv` | Episodes 1 and 2; 5, 6 and 7 |

- Upper or lower case does not matter (`s01e05` works).
- The **season always comes from the file name**, never from the folder name. For specials, use `S00E01`.
- A hyphenated range fills up to 20 episodes starting from the first.
- If the **same episode** appears in two files (for example 1080p and 720p), StarFlix **keeps the first** one it found, in alphabetical order, and ignores the other.

### Series name

1. If the file is **inside a series folder**, that folder's name (the first one below the library folder) is the series name.
2. If the file is directly in the library folder or in a season folder, the **text before the episode number** in the file name counts (`Show.S02E10.720p.mkv` → Show).
3. If the library folder itself points to a series (`Season 1/S01E01.mkv`), the **library folder's name** counts.

Folders recognized as a season, which are **not** taken as a series name: `Season 1`, `Temporada 1`, `Saison 1`, `Staffel 1`, `S1` (with 1 or 2 digits, with or without a separator) and `Specials` or `Especiais`.

The year in parentheses in the folder (`Breaking Bad (2008)`) helps tell apart series with the same name. With no year in the folder, StarFlix uses the only existing series with that title.

> [!IMPORTANT]
> The **series folder's** name is what links new episodes to the series. Do not rename the folder after it has been identified: the next scan will treat it as a new series.

### Identification on TMDB

The series is searched by name (and year, if any), with the same rule as movies: first result, and a new attempt without the year. To fix it, use **Fix Match…** on the item.

## Other Videos

There is no naming rule. Each video, including in subfolders, becomes an item and the **title is the file name without the extension**. Nothing is searched in metadata agents, and folders such as `extras` and `sample` are **not** ignored.

## Ignored files and folders

| Rule | Applies to |
|-|-|
| Names starting with `.` | All types |
| `extras`, `featurettes`, `sample`, `samples`, `trailers`, `behind the scenes`, `deleted scenes`, `interviews`, `scenes`, `shorts`, `other` folders | Movies and Series |
| Files ending in `sample` or `trailer` (`Filme-trailer.mkv`, `x.sample.mkv`) | Movies and Series |
| Extensions other than `.mp4 .mkv .avi .mov .webm .m4v .wmv .ts .flv .mpg .mpeg` | All types |

A movie named `Trailer Park Boys.mkv` gets through: the word is only ignored at the **end** of the name.

## Local covers and images

With the **Use local assets** option on in the library, images in the **movie's or series' own folder** take priority over those downloaded from TMDB:

| Image | Accepted names |
|-|-|
| Poster | `poster`, `folder`, `cover` |
| Background | `fanart`, `backdrop` |

- Accepted extensions: `.jpg`, `.jpeg`, `.png`, `.webp`; maximum size of 10 MB per image
- The folder must be **exclusive** to the item. A `poster.jpg` at the library root, or in a season folder, does **not** count
- Fields you locked while editing the item are not replaced

```text
Filmes/
└── Matrix (1999)/
    ├── Matrix (1999).mkv
    └── poster.jpg
```

## Verification

1. Run **Scan files** on the library ([Libraries](EN-Libraries)).
2. Check that each item's title, year and cover match what you expect.
3. Items without a cover or with a raw title indicate a name that does not follow the pattern.

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| Movie with another movie's cover or synopsis | No year in the name, or a same-title movie | Include the year in the name and use **Fix Match…** |
| Title with junk (`1080p`, group name) | Tag not in the list, or nothing before it | Use `Título (Ano)` |
| Movie with no year when the name has one | The year is stuck to other words | Put it in parentheses |
| Episode does not appear | Name without `SxxEyy` or `NxNN` | Rename with the season and episode number |
| Episodes in a duplicate "new" series | Series folder renamed, or a different name in each file | Standardize the series folder name |
| Series named after the library folder | The library points inside the series, and the files do not carry its name | Point the library to the folder **above** the series |
| Only one of two files of an episode appears | Duplicate: StarFlix keeps the first | Keep a single file per episode (see [Optimized Versions](EN-Optimized-Versions)) |
| Specials do not appear | No `S00E01` in the name | Name with season 0 |
| `poster.jpg` is not used | Option off, or the file is in a shared folder | Turn on **Use local assets** and put the file in the item's folder |
| Unmatched item | Title not found on TMDB | **Fix Match…** on the item |

## Next steps

[Metadata Agents](EN-Metadata-Agents) · [Libraries](EN-Libraries) · [Collections and Lists](EN-Collections-and-Lists)
