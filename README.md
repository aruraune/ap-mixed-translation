# Azur Promilia (JP) English patch - text release (format 2)

Release: 2026-12-19 03:08 UTC+8 (game 1.0.2)

## Where the English comes from

This is a mixed translation: each line uses the best source available for it.

- **Human-reviewed translations** from [torikushiii/AzurPromiliaEnglish](https://github.com/torikushiii/AzurPromiliaEnglish)
  (MIT License, Copyright (c) 2026 AP-English contributors). Their reviewed lines take priority over the other
  sources below. We change them only to use official names and to make small fixes (broken formatting or
  tags, leftover machine-translation errors, text that does not display correctly in this patch).
- **Official names and terms** from the official site, [azurpromilia.playpark.com](https://azurpromilia.playpark.com/en/),
  whenever an official English name exists. These are used everywhere, also in reviewed lines.
- **Some translations and names** from the CPDD community translation,
  [Lani27/azur-promilia-english-patch](https://github.com/Lani27/azur-promilia-english-patch).
- **Some translations** from Acedy's translation.
- **Some names** from the [Azur Promilia fandom wiki](https://azur-promilia.fandom.com/wiki/Azur_Promilia_Wiki).
- **Machine translation** by DeepSeek (deepseek-flash) and by Claude, for lines no source above covers.
- DeepSeek (deepseek-flash) was also used to **pick between translations** from the different sources, and to
  apply corrections so names and terms stay consistent across all lines.

Thanks to everyone behind these projects.

## Files

The launcher updater (AzurPromiliaJP-EnglishUpdater.zip) downloads these CSVs and builds the English
game files on the player's PC from the game's **original** files. `manifest.json` is signed
(`manifest.sig`, Ed25519) and pins, for each file, the original it must start from and the exact
result (SHA-256 and size); anything else is refused.

- `text/pool.csv` (jp, en): text for the string pool
- `text/statictext.csv` (key, jp, en): UI labels in the static text bundle
- `news/news.csv` (jp, en): news articles

Originals this release is built from (`.res` paths). The updater takes them from the game folder or its
`.apen-backup` when the SHA-256 matches, else downloads them from the game's own resource server
(`<host>/<file name>`, hosts below) and checks the SHA-256 again; an already patched file is never used.

Hosts: `https://pjs-static.azurpromilia.jp/project-3/jp/windows`, `https://pjs-static-back.azurpromilia.jp/project-3/jp/windows`

| File | Size | SHA-256 |
|---|---|---|
| `raw_base_package/BundleFiles/ncyzlg8lnuikgnj4o9zwtw.r` | 137,370,933 | `189b2b3aaee725415f34708abe609c9059c932a442197c6dc999c4b38bfb1989` |
| `default_package/BundleFiles/qdfevq5hs3qgubrgdwoyua.r` | 5,059,948 | `f4f0fc7598c91ee19dcb78db6553374afb9776969182bf3a4369c529e69a8061` |

The `main` branch carries the older format-1 releases (prebuilt files) for updaters installed before.
