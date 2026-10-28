Versão em português: [FAQ](FAQ)

Short answers to the most frequent questions about StarFlix, with a link to the page that explains each subject in full. For errors and messages, see [Troubleshooting](EN-Troubleshooting).

## Before you begin

- Know which version you use: it appears in `/api/server-info` and is the same as the app's ([Updating the App](EN-Updating-the-App))

## General

### What is StarFlix?

Your own local video server for Linux, with a Plex-style look. It organizes the videos in server folders into libraries and plays them in the browser and in the Android apps ([Home](EN-Home)).

### Does StarFlix run on Windows, macOS or Docker?

There is no documented installation for them. The server is for **Linux**: the [installer](EN-Installation) requires Debian or Ubuntu with systemd; on other distributions, use the [Manual Installation](EN-Manual-Installation) ([Requirements](EN-Requirements)).

### Is there an app for iPhone or iPad?

No. The apps are **Android** only (phone and Android TV/Google TV), with Android 7.0 or newer. On iPhone, iPad and computer, use the site in the browser ([Android Apps](EN-Android-Apps)).

### What video formats does StarFlix accept?

`.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.m4v`, `.wmv`, `.ts`, `.flv`, `.mpg` and `.mpeg` ([Libraries](EN-Libraries)).

### Do I need to pay or create an account with any service?

StarFlix does not ask for an account of its own. For covers, synopses and subtitles, it uses external agents (TMDB, TheTVDB, OMDb, SubDL), each with **your own API key**. Without the TMDB key, nothing is identified and items appear only with the file title ([Metadata Agents](EN-Metadata-Agents)).

## Installation and updating

### How do I update the server?

Run the installer again: it updates the code and preserves your `data/` ([Updating](EN-Updating)).

### Does StarFlix notify me when a new version comes out?

No. Follow the repository and use [Updating](EN-Updating) to update.

### Can I change port 32000?

Yes, in **Settings → Server**, from 1024 to 65535 ([Server and Network](EN-Server-and-Network)).

## Libraries and names

### Why did my movie appear with another movie's cover?

Almost always the year is missing from the file name, or there is a title with the same name. Use `Title (Year)` and **Fix Match…** on the item ([File Naming](EN-File-Naming)).

### Does StarFlix delete or rename my video files?

No. It only touches its own data (`data/`), the downloaded subtitles and the optimized versions ([Security](EN-Security)).

## Playback

### Why does the video take long to start or stutter?

The server is probably **transcoding**. Transcoding uses only the CPU (StarFlix does not use the GPU). Prefer direct play, lower the **Maximum height when converting** or generate an optimized version ([Playback](EN-Playback), [Performance and Tuning](EN-Performance-and-Tuning), [Optimized Versions](EN-Optimized-Versions)).

### Why does the Skip intro button not appear?

The item has no marker (automatic detection needs `fpcalc`) or your preference is set to **Never** ([Skip Intro and Credits](EN-Skip-Intro-and-Credits)).

### Where do the subtitles come from?

From `.srt` files next to the video, from embedded tracks (text only) and from SubDL, with the key saved ([Subtitles](EN-Subtitles)).

## Users and access

### What is the difference between account, profile and access?

An **account** is the username and password; a **profile** is who is watching (each with its own progress and lists); **access** defines which libraries the account sees ([Users, Profiles and Access](EN-Users-Profiles-and-Access)).

### I forgot the administrator password. Now what?

Another administrator changes the password in **Settings → Users → Edit**. If you are the **only** administrator, there is no official command: see the manual procedure in [Forgot the password](EN-Users-Profiles-and-Access#forgot-the-password).

## Access from outside your home

### Can I access StarFlix over the internet?

You can, but StarFlix has **no built-in HTTPS**. Use a reverse proxy with HTTPS and read [Security](EN-Security) before exposing the port ([Server and Network](EN-Server-and-Network)).

## Backup

### Does the backup keep everything?

No: the `.zip` keeps only the database (`starflix.db`) and the avatars. Covers, subtitles and optimized versions are left out ([Backup and Restore](EN-Backup-and-Restore)).

## Verification

If the answer did not solve it, follow the [quick diagnosis](EN-Troubleshooting#quick-diagnosis).

## Next steps

- [Troubleshooting](EN-Troubleshooting)
- [Glossary](EN-Glossary)
