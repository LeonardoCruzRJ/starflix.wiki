Versão em português: [Roteiro](Roteiro)

What the project still has pending in V697 (1.0.697): checks on a device recorded in the TODO and known limitations. It is not a list of promises.

## Before you begin

- The repository **does not publish a roadmap of new features**. This page only gathers what is recorded as pending in `create.md` and what the documentation already points out as a limitation
- What has already been delivered is in [Changelog](EN-Changelog)

> [!NOTE]
> Dates and priorities do not exist in the project. To suggest something, open an *issue* ([Contributing](EN-Contributing)).

## Pending items recorded in the TODO

All of them are manual checks, done in the browser or on the device; the code for these steps has already been delivered.

| Step | What is left to check |
|-|-|
| 54.5 | Top bar of the other pages on the phone, Search and Library: colors and sizes against the reference |
| 55.10 | Phone player in landscape: header, icons, option sheets, Quality keeping the position, timer, display mode, queue, PiP and progress saved on every exit path |
| 59.40 | In the browser: Agents and libraries without a language selector, and the language change in Account updating the library ([Languages](EN-Languages)) |
| 60.4 | Changing the port in Settings → Server (restart and redirect), phone and TV finding the server again, and the personal language applying to the whole site ([Server and Network](EN-Server-and-Network)) |

> [!IMPORTANT]
> The Android app's README still warns **Kotlin not compiled**, validate on the device, for both the phone and the TV. There is no automatic test for the app ([Development](EN-Development)).

## Known limitations

V697 behaviors that the wiki documents and that have no recorded fix yet:

| Topic | Situation | Where to read |
|-|-|-|
| **New version notice** | The app and the site do not warn you; compare your version with the [Changelog](EN-Changelog) | [Updating](EN-Updating), [Updating the App](EN-Updating-the-App) |
| **Login block** | It is per IP; behind a reverse proxy everyone appears with the proxy's IP | [Security](EN-Security), [Server and Network](EN-Server-and-Network) |
| **Service user** | The systemd unit runs as `root` | [Security](EN-Security) |
| **Administrator password** | Setup accepts 4-character passwords; use a strong password | [Security](EN-Security) |
| **Backup** | The `.zip` keeps only `starflix.db` and `avatars/`; covers, subtitles and `optimized/` are left out | [Backup and Restore](EN-Backup-and-Restore) |
| **Installer** | Requires Debian or Ubuntu (`apt`) and systemd; other distributions only by manual installation | [Installation](EN-Installation), [Manual Installation](EN-Manual-Installation) |
| **License** | There is no `LICENSE` file | [Contributing](EN-Contributing) |

## Verification

1. Compare the pending items table with the project's `create.md` (`[ ]` items)
2. Confirm your version before reporting something as pending

```bash
curl -s http://localhost:32000/api/server-info
```

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| A feature you want is not here | There is no published feature roadmap | Open an *issue* |
| A listed limitation no longer happens | The page describes V697 | See the [Changelog](EN-Changelog) and the version you use |

## Next steps

- [Changelog](EN-Changelog)
- [Contributing](EN-Contributing)
- [Troubleshooting](EN-Troubleshooting)
