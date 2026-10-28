Versão em português: [Traduzir o StarFlix](Traduzir-o-StarFlix)

How to fix an existing translation or add a new language to StarFlix V697 (1.0.697): where the texts live, the key format, the checking scripts and the generation of the Android app texts.

## Before you begin

- Access to the project folder, with the server's Python 3 ([Project Structure](EN-Project-Structure))
- An editor that saves in **UTF-8**
- Know how the user chooses the language ([Languages](EN-Languages))

> [!NOTE]
> The 10 current languages are `pt-BR` (the source language), `en-US`, `es-ES`, `ru-RU`, `fr-FR`, `de-DE`, `it-IT`, `ja-JP`, `zh-CN` and `tr-TR`. The translations were made by AI and may need review by native speakers; corrections are welcome ([Contributing](EN-Contributing)).

## How the texts work

Every interface text comes from a catalog in `i18n/<code>.json`: a plain JSON object, from key to text.

```json
{
  "common.save": "Save",
  "common.items.one": "{n} item",
  "common.items.other": "{n} items"
}
```

| Element | Rule |
|-|-|
| **Key** | The same in every language; only the value changes. Never rename a key in only one language |
| **Variable** | `{name}`, such as `{n}` and `{y}`; keep the name and translate only the surrounding text. The order can change in the translation |
| **Plural** | The key gets the suffix `.one`, `.few`, `.many` or `.other`, according to the language's categories. The `n` variable decides which one is used |
| **`fmt.*`** | The language's dates, months, duration and decimal and thousands separators (`fmt.date`, `fmt.month.1` to `12`, `fmt.dec_sep`, `fmt.thou_sep`) |
| **`android.*`** | Android app texts; the `i18n_build.py` script converts them into Android resources |

When a key is missing in the requested language, the server uses `en-US`, then `pt-BR` and, last, shows the key itself. That is why an incomplete translation does not break the screen ([Architecture](EN-Architecture)).

Plural categories per language, as the server applies them:

| Languages | Categories used |
|-|-|
| `ja`, `zh` | `other` |
| `ru` | `one`, `few`, `many`, `other` |
| `pt`, `fr` | `one` (0 and 1) and `other` |
| `en`, `es`, `de`, `it`, `tr` | `one` (exactly 1) and `other` |

## Fix a translation

1. Open `i18n/<code>.json` and edit the key's **value**
2. If the key has a variable (`{n}`) or a plural suffix, keep them
3. Check the result:

```bash
python3 scripts/i18n_check.py
```

4. If the key starts with `android.`, generate the Android texts again:

```bash
python3 scripts/i18n_build.py
```

5. For the site, reload the page with `Ctrl+Shift+R`: the catalog is cached in the browser and checked again with `ETag`

> [!TIP]
> The server reloads the catalog when the file changes. You do not need to restart the service to see a fix on the site.

## Add a new language

Example with Polish (`pl-PL`). Replace the code with yours.

1. Copy an existing catalog and translate the **values**:

```bash
cp i18n/en-US.json i18n/pl-PL.json
```

2. In `server/i18n.py`, add the language to the `LANGS` list, with the name **in its own language**:

```python
("pl-PL", "Polski"),
```

3. If the language has a plural rule different from those listed above, add it to `plural_category()` (`server/i18n.py`) and to `PLURAL` (`scripts/i18n_check.py`)
4. In `scripts/i18n_build.py`, add the language to `FOLDERS`, with the name of the Android resource folder:

```python
"pl-PL": "pl",
```

5. Adjust the `fmt.*` fields (months, date format, separators) in the JSON itself
6. Generate the Android texts:

```bash
python3 scripts/i18n_build.py
```

7. For **titles, synopses and subtitles** to follow the language too, add the line to `MAP` in `server/meta_lang.py`, with the TMDB, TheTVDB and SubDL codes (check each one in the service's documentation; those in the example are illustrative):

```python
"pl-PL": ("pl-PL", "pol", "PL"),
```

8. Restart the service and check:

```bash
sudo systemctl restart starflix
```

> [!IMPORTANT]
> Without step 7, the **interface** changes to the new language, but the **metadata** does not follow the change. The repository's `README.md` does not mention this step.

## Verification

The checker compares all languages with `pt-BR`:

```bash
python3 scripts/i18n_check.py
```

Expected output, with no pending items (the number of keys varies):

```text
idiomas: de-DE, en-US, es-ES, fr-FR, it-IT, ja-JP, pl-PL, pt-BR, ru-RU, tr-TR, zh-CN · chaves em pt-BR: 1555
[OK] chaves faltando/sobrando
[OK] placeholders diferentes
[OK] plurais
[OK] chaves sem uso
[OK] literais fixos em português
```

The checker prints its output in Portuguese: `idiomas` is languages, `chaves em pt-BR` keys in pt-BR, `chaves faltando/sobrando` missing/extra keys, `placeholders diferentes` different placeholders, `plurais` plurals, `chaves sem uso` unused keys and `literais fixos em português` hard-coded Portuguese literals.

The checker exits with code 1 if it finds any problem. To run only one part, use `--only` with `keys`, `vars`, `plural`, `unused` or `literals`; `-v` shows the details.

Also check that the Android resources are up to date:

```bash
python3 scripts/i18n_build.py --check
```

Expected output:

```text
i18n_build: 11 arquivos, 0 diferem
```

Then open **Personal Settings → Settings → Language** and choose the new language ([Languages](EN-Languages)).

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| `i18n_check` reports *`chaves faltando/sobrando`* (missing/extra keys) | The new catalog does not have the same keys as `pt-BR` | Copy the missing keys and delete the extra ones |
| Reports *`placeholders diferentes`* (different placeholders) | A variable (`{n}`) was translated or deleted | Restore the variable name as it is in `pt-BR` |
| Reports *`plurais`* (plurals) | Categories of the language are missing (for example `.few` in Russian) | Add the language's suffixes |
| Reports *`chaves sem uso`* (unused keys) | A key that no code uses | Delete it, or register the prefix in `i18n/allow.txt` with `key` |
| Reports *`literais fixos em português`* (hard-coded Portuguese literals) | Text written directly in a template, JavaScript, Python or Kotlin | Move the text to the catalog; exceptions go in `i18n/allow.txt` or in an `i18n-ok` comment on the line |
| The new language does not appear in the list | Missing from `LANGS` (`server/i18n.py`) | Step 2 |
| The Android app stays in Portuguese | `FOLDERS` or the `android.*` keys are missing in the new language | Steps 4 and 6; a missing key falls back to `pt-BR` |
| `i18n_build --check` reports differences | The generated resources do not match the catalogs | Run `python3 scripts/i18n_build.py` and do not edit the `strings.xml` files by hand |
| Text appears in English on the site | The key is missing in the language and the server used `en-US` | Translate the key |
| Broken accents | File saved outside UTF-8 | Save in UTF-8 |

> [!CAUTION]
> The Android `strings.xml` files are **generated**. Always edit the JSON in `i18n/` and run `i18n_build.py`.

## Next steps

- [Development](EN-Development)
- [Contributing](EN-Contributing)
- [Languages](EN-Languages)
