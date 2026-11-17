# Command Line

```bash
python3 bfp.py <command> [options]      # from the repo
bfp <command> [options]                 # when installed with pip
```

| Command | Purpose |
|---|---|
| `update` | fetch the newest sources and rebuild the catalog |
| `list` | show catalog profiles |
| `install` | install profiles into Bambu Studio |
| `export` | write standalone profiles into a folder for importing by hand |
| `cleanup` | list and clean up your existing filament presets |
| `app` | open the [[Companion App]] |
| `fetch` | only fetch the sources (part of `update`) |
| `build` | only build the catalog from the fetched sources (part of `update`) |

Exit code 0 means success, 1 an error or a cancelled action. Errors are printed as `Error: …`.

## Selecting profiles

`list`, `install` and `export` take the same filters; each can be repeated, and repeated values are alternatives:

| Option | Match |
|---|---|
| `--vendor` | brand, substring, case-insensitive (`--vendor sunlu`) |
| `--material` | material folder, exact, case-insensitive (`--material PLA`) |
| `--name` | product, substring, case-insensitive (`--name matte`) |
| `--profiles` | catalog folder (default: `<data folder>/profiles`) |

```bash
python3 bfp.py list --vendor eSUN --vendor SUNLU --material PLA --material PETG
```

## update

```bash
python3 bfp.py update            # newest sources
python3 bfp.py update --pinned   # the commits of the last successful build
```

| Option | Default |
|---|---|
| `--cache` | `<data folder>/sources` |
| `--lock` | `<data folder>/sources.lock.json` |
| `--manual` | `manual/` in the repo |
| `--out` | `<data folder>/profiles` |
| `--printer` | `Bambu Lab P1S 0.4 nozzle` |
| `--pinned` | off |

The lock file is only written after the catalog was built, so `--pinned` always returns to a working state.
`--out` must be an empty folder or an existing catalog; the tool never empties other folders.

## install

```bash
python3 bfp.py install --vendor Elegoo --material PLA --dry-run
python3 bfp.py install --vendor Elegoo --material PLA
```

| Option | Meaning |
|---|---|
| `--dry-run` | show new / unchanged / already present, write nothing |
| `--all` | allow installing without a filter (not recommended, see the cloud limit) |
| `--overwrite` | overwrite presets with the same name without asking |
| `--yes` | do not ask for confirmation |
| `--force` | write even while Bambu Studio is running |
| `--data-dir` | Bambu Studio data folder |
| `--user` | account folder (Bambu account ID or `default`) |
| `--backup-dir` | where backups go |

Output lines are `[new]`, `[unchanged]` or `[EXISTS]` (same name, different content). Without a terminal (or with
`--yes`) existing presets are skipped unless `--overwrite` is given. With several user folders and no terminal,
pass `--user`.

## export

```bash
python3 bfp.py export --vendor Geeetech --material PLA --out ./export
```

Writes standalone profiles that you import in Bambu Studio with *File → Import → Import Configs*.
The base values come from the installed Bambu Studio (`--data-dir` or found automatically), otherwise from the
fetched sources (`--cache`).

## cleanup

```bash
python3 bfp.py cleanup --generic                         # everything filed under "Generic"
python3 bfp.py cleanup --not-for "P1S 0.4"               # presets for other printers only
python3 bfp.py cleanup --vendor eSUN --list-file cleanup.md
python3 bfp.py cleanup --generic --delete-local --dry-run
python3 bfp.py cleanup --merge-brands --dry-run          # "eSUN 3D" → "eSUN", "Tinmorry" → "TINMORRY"
```

| Option | Meaning |
|---|---|
| `--vendor` | brand or part of the name |
| `--name` | part of the name |
| `--generic` | only presets Bambu Studio files under "Generic" |
| `--from-tool` | only presets installed by this tool |
| `--not-for PRINTER` | only presets that certainly do not apply to this printer |
| `--delete-local` | delete the selected local presets (backup first) |
| `--list-file FILE` | write a Markdown checklist for deleting in Bambu Studio |
| `--merge-brands` | merge brands spelled differently (see [[Cloud Sync and Cleanup]]) |

plus `--data-dir`, `--user`, `--backup-dir`, `--dry-run`, `--yes`, `--force` as for `install`.
Listing works while Bambu Studio is open; deleting does not. Cloud presets are never deleted locally,
see [[Cloud Sync and Cleanup]].

## fetch and build

`fetch` (`--cache`, `--lock`, `--pinned`, `--only SOURCE`) and `build` (`--cache`, `--lock`, `--manual`, `--out`,
`--printer`) are the two halves of `update`. `build` is handy offline, e.g. after editing [[Own Values]].
