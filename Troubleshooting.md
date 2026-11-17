# Troubleshooting

### "aborted because Bambu Studio is running"

Close Bambu Studio completely and try again (the Flatpak process is called `bambustu_main`). `--force` writes
anyway, but Bambu Studio may then overwrite the change when it exits.

### "Several user folders found … Please choose one with an option."

You have presets for more than one account (or for `default`, i.e. not logged in). In a terminal the tool asks;
otherwise pass `--user <account ID>` or `--user default`. The app preselects the account that is active in
Bambu Studio.

### "no Bambu Studio installation found"

Start Bambu Studio once so that it creates its data folder, or pass it with `--data-dir`
(see [[Installation]] for the usual places).

### "system profiles of the installation not found; start Bambu Studio once"

The data folder has no `system/BBL/filament` yet. Start Bambu Studio once and let it finish loading.

### `[EXISTS]` / "Already present with different content"

A preset with the same name exists but its content differs: you edited it in Bambu Studio, it was installed by an
older version of the tool (e.g. with a German description before 0.2.0), or the sources have new values.
It is only overwritten if you tick it in the app or confirm on the command line (`--overwrite` without asking).
Overwriting keeps the preset's cloud link.

### An installed profile still shows up under "Generic"

It was imported from a slim catalog file (which inherits from a Generic profile) instead of being installed. Use
`install`, or `export` and import the exported files. See [[Bambu Studio Internals]].

### A brand shows up twice in Bambu Studio

Bambu Studio lists every spelling of a brand separately ("eSUN" and "eSUN 3D", "TINMORRY" and "Tinmorry"). Run
`python3 bfp.py cleanup --merge-brands --dry-run` or use *Merge spellings…* in the app; see
[[Cloud Sync and Cleanup#brands-under-several-spellings]].

### A deleted profile came back

It was synced with the cloud. Delete it in Bambu Studio under *File → Batch Preset Management*.
See [[Cloud Sync and Cleanup]].

### "the number of presets cached in the cloud has exceeded the upper limit"

The Bambu cloud does not accept more filament presets for your account. Delete presets you do not need in
*Batch Preset Management*; new ones beyond the limit only work locally.

### "git not found. Please install Git"

The sources are fetched with Git. Install it (Windows: `winget install Git.Git`) and run the command again.

### `bfp update` fails or reports skipped files

- `<source>: skipped N unreadable files` is only a note: a source contains files the tool cannot read, the rest is
  used.
- If the update fails (network, a source changed its layout), the previous catalog stays untouched.
  `python3 bfp.py update --pinned` rebuilds from the commits of the last successful build.
- `… is not empty and holds no generated profiles` means `--out` points to a folder that is not a catalog; the tool
  refuses to empty it. Use an empty folder.

### A filament is missing from the catalog

Open `REPORT.md` in the catalog folder. It lists every skipped filament with the reason:

| Reason | Meaning |
|---|---|
| system profile exists | Bambu Studio already ships a profile for it; use that one |
| too hot for the nozzle / bed | needs at least more than 300 °C nozzle or 100 °C bed |
| no matching base profile | no Generic profile in Bambu Studio fits the material (e.g. PEEK, plain PPA) |
| wrong diameter | not available in 1.75 mm |
| unmatched | the sources give no recognisable material |

You can add it yourself with [[Own Values]].

### The app does not open

The address is printed in the terminal (`Companion app running at http://127.0.0.1:…`); open it by hand or use
`--no-browser`. If port 8765 is taken, a free port is used automatically. The app only accepts `127.0.0.1` and
`localhost` as host names.

### "The profiles were built by an older version: rebuilding them"

The catalog format changed with a new version of the tool; the catalog is rebuilt once, automatically.
