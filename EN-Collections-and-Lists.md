Versão em português: [Coleções e Listas](Coleções-e-Listas)

StarFlix has three ways to group titles: **collections** (created by the administrator, the same for everyone), **playlists** (yours, private) and **My List** (one per profile). Any of them can be built by hand; collections and playlists can also be **smart**, calculated by rules. This page explains each one, where the menu is and what each screen does not do.

## Before you begin

- At least one **Movies** or **Series** library with items already scanned ([Libraries](EN-Libraries))
- An **administrator** account to create and edit **collections**; any account creates **playlists**
- Collections and playlists always belong to **a single library**: you cannot mix movies from one library with movies from another

## Which one to use

| | Collection | Playlist | My List |
|-|-|-|-|
| Who creates it | Administrator | Any account | Any profile |
| Who sees it | Everyone with access to the library | **Only the account that created it** (all its profiles) | Only the **profile** |
| Covers | One library | One library | Movies and series from **any** library the account can access |
| Item order | Year (oldest first) and then title | The order in which they were added | Most recent first |
| Can be smart | Yes | Yes | No |
| Shows up in the apps | Phone and TV | Phone and TV | Phone and TV |

> [!NOTE]
> In series, the item is the **whole series**, never a single episode. In **Other Videos** libraries, the item is the video.

## Collections

A collection gathers titles from one library (a saga, a director, a theme). Only the administrator creates, edits and deletes; other users just see and watch.

### Create a collection

1. Open the library and, in the **Library** tab, select the items (check the circle in the poster's corner)
2. In the selection bar, click **Add to…** and choose **Add to collection…**
3. In the **Add to Collection** window, choose an existing collection (there is a search in **Search Collections**) **or** type a name in the footer and click **Create**
4. The page reloads with the collection in the **Collections** tab

Shortcuts that lead to the same window:

| Where | How |
|-|-|
| **Add to…** button in the library bar | Adds **all items in the current view** (it respects filter, genre and sorting). An empty view shows **No items in this view.** |
| ⋮ menu of a poster | **Add to → Add to collection…** |
| Selection with items from different libraries | Does not work: **Select items from the same library.** |

The name suggested on creation is the title of the chosen items (up to 3, joined by "and"); with more items, the library name. Names are up to **100 characters** and **cannot repeat in the same library**, ignoring uppercase and lowercase (**A collection with that name already exists**).

### Work on a collection

| Action | How |
|-|-|
| Add more items | Repeat **Add to… → Add to collection…** and choose the collection |
| Take an item out | Inside the collection, the poster's ⋮ menu **→ Remove from collection**, or select items and use **⋯ → Remove from collection** |
| Edit name, summary and images | On the collection page, click the **gear** over the poster (title, sort title, content rating, summary, labels, poster, background, logo and square) |
| Delete | On the collection page, **⋯ → Delete collection** menu. Only the collection goes away: the items and the video files **stay** |
| Rate | The collection also accepts stars, per profile |

Without a poster of its own, the collection uses the **first item's** poster; without a background of its own, the background of an item that has one. When you open the collection, the play button starts with the **first item the profile has not watched**, and the **Shuffle** button picks a random item.

> [!NOTE]
> Items that leave the library (deleted file or removed folder) leave the collections in the next scan. Deleting the **library** deletes its collections.

### Collection Mode: loose items or only the collection

It sets what the **Library** tab shows for a movie that is in a collection:

| Mode | Effect |
|-|-|
| **Library default** | Follows what is in **Libraries → Advanced → Collections** |
| **Hide collection items in the Library tab** | The grid shows the collection card in place of its items |
| **Show the collection and the items** | The grid shows the collection card **and** the items |

Each collection can have its own mode in **Edit → Advanced → Collection Mode**; with no choice, the library default applies ([Libraries](EN-Libraries)). In both modes, collection cards only show up in the grid with the **All** filter and no genre chosen. In the **Recommended** and **Collections** tabs, collections always show up.

### Who sees the Collections tab

The administrator sees the **Collections** tab in every library. Other users only see it when at least one collection exists there. Collections also show up in the global search (by title) and as a **Collections** row on Home ([Customization](EN-Customization)).

## Playlists

A playlist is yours: it is for a marathon, a movie night, a "watch later" list by theme. **Other users do not see it**, but all the profiles of your account share the same playlists.

### Create and fill

1. Select items in the **Library** tab (or use the library bar to take all items in the view)
2. Click **Add to… → Add to playlist…**
3. Choose a playlist (there is a search in **Search playlists**) or type a name and click **Create**
4. **Playlist "name" created with N items.** appears

- Items go in **at the end**, in the order you chose them; a repeated item is ignored
- The name cannot repeat among **your** playlists in the same library (**A playlist with that name already exists**)
- The library's **Playlists** tab only shows up when you have at least one playlist there
- On Home, the **Recent Playlists** row shows yours ([Customization](EN-Customization))

### The playlist page

Open the playlist from the tab or from Home. The page shows the numbered items, with year, duration and progress, and the playlist's **total duration** (for example, `5min`, `3h 05min` or, from 24 hours on, `2 dias, 6h`; this text is not translated). In series, each item's duration is the sum of its episodes.

| Action | How |
|-|-|
| Play | Play button: starts with the first unwatched item |
| Shuffle | **Shuffle** button |
| Player queue | The item's ⋮ menu: **Play next** or **Add to queue** |
| Take an item out | The item's ⋮ menu **→ Remove from playlist** |
| Rename, summary and images | **Edit Playlist** (title, summary, poster, background, logo and square; image up to 10 MB in JPG, PNG or WebP, by file or URL) |
| Delete | **Delete playlist**. The items and the files are not deleted |

Without a poster of its own, the playlist card shows a grid with the posters of the **first 4** items.

> [!NOTE]
> There is no way to **reorder** the items of a playlist in V697. To change the order, remove and add again in the order you want.

> [!IMPORTANT]
> The playlist only opens while your account has access to its library. If an administrator removes the access, the playlist disappears from the screen and opens again when the access returns ([Users, Profiles and Access](EN-Users-Profiles-and-Access)).

## Smart collections and playlists

A **smart** collection or playlist does not store items: it stores **rules**, and StarFlix recalculates the items every time you open it. A new movie that matches the rules gets in by itself; one that stops matching leaves.

### Create

1. In the **Library** tab, click **Add to…** and choose **Create Smart Collection** (administrator only) or **Create a Smart Playlist**
2. The **Advanced Filters** panel opens above the grid. Add rules with **Add rule**; the grid shows **live** which items match
3. Choose **Match all of the following** (AND) or **Match any of the following** (OR)
4. If you want, fill in **Limit to** (from 1 to 10,000 items)
5. Click **Save as…**, choose the type (**Collection** or **Playlist**), give it a **Name** and save
6. A collection opens its own page; a playlist shows **Playlist "name" saved (N items).**

Use **Exit advanced filters** to close the panel without saving and **Clear rules** (⋯ menu of the panel) to start over.

### Fields and operators

| Field | Operators | Value |
|-|-|-|
| **Title** | contains, does not contain, is, is not | Text (ignoring accents and uppercase/lowercase) |
| **Year** | is, is not, greater than, less than | Number |
| **Genre** | contains, does not contain, is, is not | Text (the field suggests the library's genres) |
| **Watched** | is, is not | **Yes** or **No** |
| **Date added** | before, after | Date `YYYY-MM-DD` |
| **Rating** | greater than, less than | Number (the item's score) |

- Each rule needs a value: **Add at least one rule with a value.** Incomplete rules are ignored when saving
- At most **20 rules** per collection or playlist
- In series, **Date added** uses the date of the **last episode** added, like the library's **Date Added** sorting
- Items without a year do **not** match **greater than** and **less than**, and do match **is not**
- Items appear in alphabetical order; **Limit to** cuts the list in that order

> [!WARNING]
> The **Watched** rule depends on **who is looking**: it uses the progress of the **profile** that opened the page. A smart collection with **Watched is No** shows each profile what it has not seen yet, and the item count changes from profile to profile.

### Limits of smart ones

- Items are **not** edited by hand: **Smart collection: the items come from the rules** and **Smart playlist: the items come from the rules**. To change the selection, the only way is to change the rules
- The V697 interface does **not** reopen the rules panel of an already saved collection or playlist. To change the rules, create a new one and delete the old one
- The name, summary and images stay editable, as in any collection or playlist

## My List

**My List** is your "want to watch" list per profile: each profile of the account has its own, separate from the others.

| Action | How |
|-|-|
| Add or remove a movie | On the movie page, button **Add Movie to My List** / **Remove Movie from My List** |
| Add or remove a series | On the series page, **Add Series to My List** / **Remove Series from My List** |
| Several at once | Select items in the library and click the **My List** icon in the selection bar. If **all** of them are already on the list, they come off; otherwise, the missing ones go in |
| View | **My List** row on Home, or the server's `/mylist` page |
| On the TV | **My Lists**, in the open side menu; add or remove with the **My List** button on the details page ([TV App](EN-TV-App)) |

- The list shows items **most recent first** and only those from libraries the account can see
- Items from a library with the **Exclude from Home** (or **Exclude from Home and global search**) visibility stay out of the **My List** row on Home; the `/mylist` page still shows them ([Libraries](EN-Libraries))
- The items on My List and the next episodes of series on My List get **priority** in the [Optimized Versions](EN-Optimized-Versions) queue
- Deleting the profile deletes its My List ([Users, Profiles and Access](EN-Users-Profiles-and-Access))

## In the Android apps

| App | What you can do |
|-|-|
| **Phone** (WebView) | Everything the web version does, with the same screens |
| **TV** | **Watch only:** opens collections (library's **Collections** tab and Home row), playlists and **My Lists**, and adds or removes items from **My List**. Creating, editing and deleting collections or playlists is web only |

See [Phone App](EN-Phone-App) and [TV App](EN-TV-App).

## Backup

Collections, playlists, rules and My List live in the `starflix.db` database, which **is included** in the `.zip` backup. The **custom images** of collections and playlists (poster, background, logo, square) live in `data/posters/` and are **not** included: after restoring, they go back to using the first item's poster until you upload them again ([Backup and Restore](EN-Backup-and-Restore)).

## Verification

- [ ] The library's selection bar shows **Add to…** with **Add to collection…** (administrator account) and **Add to playlist…**
- [ ] After creating, the **Collections** tab (or **Playlists**) shows the card with the item count
- [ ] Opening the collection shows the items and the play button
- [ ] In the **Advanced Filters** panel, the grid changes as you type a rule's value
- [ ] A new smart collection shows the items that match the rules
- [ ] The **My List** on Home shows the movie you added

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **Add to collection…** does not show up | The account is not an administrator | Use an administrator account, or create a playlist |
| **Select items from the same library.** | The selection mixes libraries | Select within a single library |
| **No items in this view.** | A filter or genre left the grid empty | Clear the filter and try again |
| **A collection with that name already exists** / **A playlist with that name already exists** | Repeated name in the library (or among your playlists) | Choose another name |
| The **Collections** tab does not show up | Regular user and the library has no collection yet | Ask an administrator, or create the first collection |
| The **Playlists** tab does not show up | You have no playlist in that library | Create a playlist in that library |
| The collection or playlist disappeared from the screen | The account lost access to the library | Give the access back in **Settings → Library access** ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |
| The collection's movies are still loose in the grid | The mode is **Show the collection and the items**, or the library default does not hide them | In **Edit → Advanced**, choose **Hide collection items in the Library tab** |
| The collection card does not show up in the grid | A filter or genre is chosen | Go back to the **All** filter, with no genre |
| **Smart playlist: the items come from the rules** | Attempt to add or remove an item by hand | Change the rules (create another playlist) |
| **Invalid date (use YYYY-MM-DD).** | Date in another format | Write `2026-10-27`, for example |
| **Invalid limit.** | Limit outside 1 to 10,000 | Use a number from 1 to 10,000 |
| The smart collection shows different numbers for each person | The **Watched** rule uses the profile's progress | That is expected; change the field if you want the same result for everyone |
| After restoring a backup, the collection's cover changed | Custom images are not in the backup | Upload the image again in **Edit** |

## Next steps

[Libraries](EN-Libraries) · [Customization](EN-Customization) · [Users, Profiles and Access](EN-Users-Profiles-and-Access) · [TV App](EN-TV-App) · [Optimized Versions](EN-Optimized-Versions) · [Backup and Restore](EN-Backup-and-Restore) · [Shortcuts and Remote Control](EN-Shortcuts-and-Remote-Control)
