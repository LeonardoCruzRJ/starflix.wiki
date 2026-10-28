Versão em português: [Personalização](Personalização)

Give StarFlix your own visual identity: change the logo and the intro animation, choose which rows appear on Home and in what order, and pin the libraries each person wants to see in the sidebar.

## Before you begin

- The logo, the animation and the **Home highlights** belong to the **server** and only the administrator changes them
- Pinning libraries in the sidebar is each user's choice
- Android does **not** use the website's logo or animation ([Android Apps](EN-Android-Apps))

## Logo and intro animation

In **Settings → Server**, on the **Site logo** and **Intro animation** cards. Each file is uploaded and applied immediately, with no Save button.

| Item | Formats | Limit | Where it appears |
|-|-|-|-|
| **Site logo** | PNG, JPG, WebP, GIF or SVG | 2 MB | Top bar and sign-in screens (login and profile selection) |
| **Intro animation** | GIF, SVG, image, MP4 or WebM | 25 MB | When the site opens |

### Change the logo

1. Click **Change logo** and choose the file.
2. Check the preview on the screen.

To go back to the original, click **Restore default** and confirm.

### Change the animation

1. Click **Change animation** and choose the file.
2. For an image, GIF or SVG, adjust the **Duration** (2 to 15 seconds; default 5). Video plays to the end, **without sound**, and does not use the duration.
3. To turn it off, uncheck **Show the intro animation when opening the site**.

**Restore default** goes back to the StarFlix animation.

### When the animation appears

The animation plays when the browser opens the site and it has been **more than 24 hours** since it last played there. The count is kept in the browser itself (`localStorage`), so each browser or device has its own.

### File rules

- The format is recognized by the **content**, not the extension. A file with a changed extension is refused
- An **SVG** with `<script>`, `foreignObject`, `iframe`, `embed`, `object`, `on...` attributes, `javascript:` or external links is refused
- Each upload creates a new file in `data/branding/` and deletes the previous one

> [!WARNING]
> The `data/branding/` folder is **not part of the StarFlix backup** (which keeps only `starflix.db` and `avatars/`). After restoring or moving, upload the logo and animation again, or copy the folder along ([Backup and Restore](EN-Backup-and-Restore)).

## Home highlights

Home is made of **rows** (Continue Watching, Popular Movies and so on). The administrator defines which ones appear, in what order and how many, in **Settings → Home highlights**. The layout applies to **all profiles**.

### Adjust

1. Drag the sections to change the order.
2. Uncheck the sections that should not appear.
3. Under **TMDB rows**, choose how many rows of TMDB lists are included (0 to 8).
4. Under **Maximum rows on Home**, enter 1 to 40.
5. Click **Save**.

**Restore** goes back to the default order and sections and deletes the saved layout.

### Sections

| Section | What it shows |
|-|-|
| **Continue Watching** | What the profile started and did not finish |
| **On Deck (next episode)** | The next episode of each series in progress |
| **My List** | The profile's list |
| **New Episodes** | Series the profile has already watched that got a new episode in the last 14 days |
| **Because you watched…** | Titles related to the last finished item, only if they exist on the server |
| **Recently Added Movies** / **Recently Added Series** | New items per library (one row per library; see **Merge Recently Added Items** in [Libraries](EN-Libraries)) |
| **Recently Added Videos** | New items from Other Videos libraries |
| **Most watched genre** / **2nd most watched genre** | The 2 genres the profile watched most; with no history, the 2 largest in the library. Only genres with **6 items or more** are included |
| **Most Watched on the Server** | Plays by all profiles in the last 30 days |
| **Collections** | Server collections |
| **Recent Playlists** | The user's playlists |

### TMDB rows

TMDB lists appear as **TMDB1, TMDB2…**. Each one shows the next list, in the order below, that has titles **that exist on your server**:

1. Now Playing in Theaters
2. Airing Today
3. On the Air
4. Popular Movies
5. Popular Series
6. Top Rated Movies
7. Top Rated Series
8. Trending This Week

Without the TMDB key ([Metadata Agents](EN-Metadata-Agents)), these rows do not appear. The language and region of the lists follow the chosen language ([Languages](EN-Languages)).

### Home rules

| Rule | Value |
|-|-|
| Maximum rows | 12 with no saved layout; 1 to 40 with a saved layout |
| Items per row | Up to 20 |
| Empty row | Disappears (most need at least 1 item; genre rows need 6) |
| Repetition | The same title appears in **at most 2 rows** |
| Libraries | Only those the user can see and that do not have **Visibility** hidden from Home ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |
| Other Videos | Only in the **Recently Added Videos** row; left out of the TMDB, genre and usage rows |

In the phone app, the highlight at the top shows the items of the **first** Home row, so the order chosen here also defines that highlight.

## Sidebar

Each user chooses the libraries that appear in **their** sidebar with **Pin / Unpin**, in the library menu. Unpinning only removes the shortcut: the library stays on Home, in search and by address ([Libraries](EN-Libraries)).

## Verification

- [ ] The new logo appears in the top bar and at `/login`
- [ ] In a private window, the animation plays when the site opens
- [ ] After saving the highlights, Home shows the rows in the new order (reload Home)
- [ ] Unchecked sections do not appear

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| "Format not accepted. Use …" when uploading | Type outside the list or changed extension | Use one of the formats in the table |
| "The SVG contains scripts or external links, which are not allowed." | SVG with blocked elements | Export the SVG without scripts and without external links |
| "File too large (maximum …)" | Over 2 MB (logo) or 25 MB (animation) | Reduce or compress it |
| Animation does not play again | It already played in the browser in the last 24 hours | Clear the site data or use a private window |
| Logo and animation gone after restoring a backup | `data/branding/` is not part of the backup | Upload the files again |
| TMDB row does not appear | No TMDB key, or no list has titles on the server | Add the key and scan the libraries |
| Genre row does not appear | The genre has fewer than 6 items | Expected |
| Row disappeared from Home | Empty for that profile, unchecked in the highlights or above the maximum number of rows | Review **Home highlights** |

## Next steps

[Libraries](EN-Libraries) · [Collections and Lists](EN-Collections-and-Lists) · [Languages](EN-Languages) · [Android Apps](EN-Android-Apps)
