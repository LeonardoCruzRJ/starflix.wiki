Versão em português: [Contribuindo](Contribuindo)

How to suggest a fix, report a problem or submit a change to StarFlix V697 (1.0.697).

## Before you begin

- A GitHub account and the `LeonardoCruzRJ/starflix` repository
- The development environment ready ([Development](EN-Development))
- Know the folder map ([Project Structure](EN-Project-Structure))

> [!NOTE]
> Suggestions and fixes are welcome: open an *issue* describing the problem or the idea, or send a *pull request*.

## Report a problem

Before opening the *issue*, look for the cause in [Troubleshooting](EN-Troubleshooting) and in the [FAQ](EN-FAQ). Include in the *issue*:

1. The StarFlix version, which appears in `/api/server-info` ([API](EN-API))
2. The Linux distribution and the Python version
3. The steps to reproduce and what you expected to see
4. The log excerpt around the error ([Monitoring and Logs](EN-Monitoring-and-Logs))

```bash
journalctl -u starflix -n 100 --no-pager
```

> [!WARNING]
> Before pasting logs, screenshots or files, remove API keys, passwords and private addresses. Never publish `scripts/.env`, the `data/starflix.db` database, backups, `keystore.properties` or `.jks` files.

## Submit a change

1. *Fork* the repository and clone your *fork*
2. Create a branch for the change:

```bash
git checkout -b fix/descricao-curta
```

3. Make the change, with the minimum code necessary
4. Run the checks ([Development](EN-Development)):

```bash
python3 scripts/smoke_test.py
```

```bash
python3 scripts/i18n_check.py
```

5. Make the *commit* with a message in the history's style (`feat(area):`, `fix(area):`, `docs:`, `test:`, `chore:`)
6. Push the branch and open the *pull request* describing what changed and how you tested it

## What the project expects

| Topic | Rule |
|-|-|
| **Texts** | No hard-coded Portuguese in the code; use the `i18n/` catalog ([Translating StarFlix](EN-Translating-StarFlix)) |
| **Generated files** | Do not edit the Android `strings.xml` by hand; run `scripts/i18n_build.py` |
| **Secrets** | Keys and passwords never go into Git; `data/` and `scripts/.env` are already in `.gitignore` |
| **Scope** | One change per *pull request*, without reformatting files you did not change |
| **Android** | There is no automatic test; say in the *pull request* whether you validated it on the phone or the TV |

> [!NOTE]
> The version (`VERSION` in `config.py`, the app's `versionName` and `versionCode`) is bumped by the maintainer on each delivery. Do not change it in your *pull request*, unless asked.

## Contribute translations

The translations of the 10 languages were made by AI and accept review by native speakers. Fix the key's value in `i18n/<code>.json`, run `i18n_check.py` and open the *pull request*. For a new language, follow [Translating StarFlix](EN-Translating-StarFlix).

## Contribute to the documentation

This wiki follows the code: every value (port, variable, path, default) must come from the project's code, never from memory. When fixing a page, point to the file and line that prove the change.

## License

> [!IMPORTANT]
> The repository has no `LICENSE` file in V697. Without a declared license, the code remains with all rights reserved to the author. If in doubt about use or redistribution, ask the maintainer in an *issue*. The Open Sans and Space Grotesk fonts in `web/static/fonts/` carry their own licenses.

## Verification

1. `smoke_test.py` and `i18n_check.py` run without new failures
2. The *commit* message follows the history's style
3. No secret appears in `git diff`

```bash
git diff --stat
```

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `i18n_check.py` reports a hard-coded literal | Portuguese text in the code | Move the text to `i18n/pt-BR.json` and the other languages |
| `i18n_build.py --check` exits with `1` | `strings.xml` does not match the catalogs | Run `python3 scripts/i18n_build.py` |
| The *pull request* includes data files | `data/` or `.env` added by force | Remove them from the *commit* and check `.gitignore` |

## Next steps

- [Development](EN-Development)
- [Translating StarFlix](EN-Translating-StarFlix)
- [Changelog](EN-Changelog)
