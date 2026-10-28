Versão em português: [Primeiros Passos](Primeiros-Passos)

From an open browser to your first movie playing: creating the administrator, a profile, the TMDB key and the first library.

## Before you begin

- StarFlix [installed](EN-Installation) and responding
- A folder on the server with videos (`mp4`, `mkv`, `avi`, `mov`, `webm`, `m4v`, `wmv`, `ts`, `flv`, `mpg`, `mpeg`)
- (Recommended) a free [TMDB](https://www.themoviedb.org/settings/api) API key

## 1. Create the administrator

1. Open `http://SERVER-IP:32000` in a browser on your network.
2. Since no user exists yet, StarFlix takes you to `/setup` automatically.
3. Enter a **username** and a **password** and confirm.
4. You will be taken to the login screen: sign in with the details you just created.

![Create administrator screen, with the Username and Password fields](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-1-setup.png)

![StarFlix login screen](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-2-login.png)

> [!IMPORTANT]
> The password must have **at least 4 characters**, but use a strong password: this account administers the whole server. The `/setup` screen only works while **no user exists**; after that it redirects to Home.

After 5 wrong login attempts in a row, access from that IP address is blocked for 5 minutes.

## 2. Create a profile

After you sign in, StarFlix asks for a **profile** (each user can have several; each one keeps its own progress, language, audio and subtitle settings).

1. Under **Who's watching?**, create a profile with a name (up to 30 characters) and, if you like, a photo.
2. Select the profile to enter Home.

![Who's watching? screen, with no profiles yet](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-3-perfis-vazio.png)

![New profile screen, with the name filled in and the Save button](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-4-novo-perfil.png)

![Who's watching? screen with one profile created](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-5-perfis.png)

## 3. Add the TMDB key

Without a key, StarFlix lists your videos, but **without covers, synopses, cast and ratings**.

1. Generate a key at [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api).
2. In StarFlix, open **Settings → Agents**.
3. Paste the TMDB key and save. It takes effect immediately, without a restart.

![Settings, Agents: TMDB, TVDB, OMDB and SubDL, not yet configured](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-7-agentes.png)

TheTVDB, OMDb and SubDL are optional; see [Metadata Agents](EN-Metadata-Agents).

## 4. Create the first library

1. Open **Settings → Libraries**.

![Settings, Libraries, with no library created](https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/imagens/en-primeiros-passos-8-bibliotecas.png)
2. Click **Add library**, choose the **type** and enter the video folder(s) on the server.

| Type | Use it for |
|-|-|
| **Movies** | One file per movie |
| **Series** | Series with episodes |
| **Other Videos** | Personal videos, concerts, courses, anything that is not a movie or series |

A library can have **several folders**. The folders are read **on the server**, and the service user (`root`, in the default installation) must be able to read all of them.

3. Finish with **Add Library**. StarFlix starts scanning the folder; a scan indicator appears while it runs.

### How to name your files

The scanner recognizes the title and year from the file name, and the season and episode from the `SxxExx` pattern:

| Type | Example |
|-|-|
| Movie | `Matrix (1999).mkv` |
| Series | `Nome da Série/Temporada 01/Nome da Série S01E03.mkv` |

All the rules are in [File Naming](EN-File-Naming); until then, these two formats already work well.

## 5. Watch

1. Go back to **Home**. After the scan and the metadata lookup, the titles appear.
2. Open a movie or episode and click **Play**.

StarFlix chooses between *direct play*, *remux* and *transcode* on its own ([Playback](EN-Playback)).

## 6. Invite other people

1. **Settings → Users**: create the accounts.
2. **Settings → Library access**: choose which libraries each user sees.

## 7. Install the apps

The **phone** and **Android TV** app is a single APK; it finds the server on the network by itself. See [Android Apps](EN-Android-Apps).

## Verification

- [ ] You enter Home with your profile
- [ ] **Settings → Agents** shows the saved TMDB key
- [ ] The library appears in the sidebar and lists the videos
- [ ] A video plays in the browser

## Common problems

| Symptom | Likely cause | What to do |
|-|-|-|
| The library stays empty | Wrong folder, no read permission, or non-standard names | Check the path, the permission and [File Naming](EN-File-Naming) |
| Titles without cover or synopsis | TMDB key missing or invalid | **Settings → Agents** |
| Movie matched to the wrong title | The file name is ambiguous | In the item's **⋯** menu, use **Fix Match…** |
| `Too many attempts`, login blocked | 5 wrong passwords in a row | Wait 5 minutes |
| Video does not play | `ffmpeg` is missing, or a codec the browser does not support | [Troubleshooting](EN-Troubleshooting) |

## Next steps

[Metadata Agents](EN-Metadata-Agents) · [Libraries](EN-Libraries) · [Users, Profiles and Access](EN-Users-Profiles-and-Access) · [Android Apps](EN-Android-Apps)
