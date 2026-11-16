# Installation

## Requirements

- **Python 3.11 or newer.** No other Python packages are needed.
- **Git**, used to fetch the sources. Windows: `winget install Git.Git`, macOS: `xcode-select --install`,
  Linux: your package manager.
- **Bambu Studio**, started at least once, so that its data folder and system profiles exist.

## Running from the repo (recommended)

```bash
git clone https://github.com/skornehl/bambu-filament-profiles.git
cd bambu-filament-profiles
python3 bfp.py app          # companion app in the browser
python3 bfp.py --help       # command line
```

`bfp.py` runs the tool straight from the checkout, nothing is installed. Update the tool with `git pull`.

Your own values in `manual/` (see [[Own Values]]) are only picked up when you run the tool from the cloned repo.

## Installing as a command

```bash
python3 -m pip install .
bfp app
```

This installs the `bfp` command. Without the repo next to it, the `manual/` folder is not available.

## First run

`list`, `install`, `export` and `app` notice that there is no catalog yet and build it once:

```
No profiles on this computer yet: fetching the sources and building the profiles (once, takes a moment) …
```

This takes about 15 seconds and a bit over 100 MB of disk space. Later runs reuse the fetched sources;
`bfp update` (or the "Update profiles" button in the app) refreshes them.

## Where files live

### The tool's data folder

| System | Folder |
|---|---|
| Linux | `$XDG_DATA_HOME/bambu-filament-profiles`, usually `~/.local/share/bambu-filament-profiles` |
| Windows | `%LOCALAPPDATA%\bambu-filament-profiles` |
| macOS | `~/Library/Application Support/bambu-filament-profiles` |

Inside:

| Path | Content |
|---|---|
| `sources/` | the source repositories, shallow and with only the files needed |
| `sources.lock.json` | the commits of the last successful build |
| `profiles/` | the catalog: `<Brand>/<Material>/<Product>.json`, plus `BUILD.json`, `INDEX.md`, `REPORT.md` |
| `backups/` | ZIP backups of your filament folder, one per write |

You can delete `sources/` and `profiles/` at any time; the next run fetches and builds them again.
Keep `backups/` as long as you might want to roll back.

### Bambu Studio's data folder

The tool looks for these folders and uses the ones that contain `BambuStudio.conf` or a `user/` folder:

| System | Folder |
|---|---|
| Linux | `~/.config/BambuStudio` (or `$XDG_CONFIG_HOME/BambuStudio`) |
| Linux, Flatpak | `~/.var/app/com.bambulab.BambuStudio/config/BambuStudio` |
| Windows | `%APPDATA%\BambuStudio` |
| macOS | `~/Library/Application Support/BambuStudio` |

If several are found, the tool asks which one to use. You can always pass the folder with `--data-dir`.
Installed profiles go to `<data folder>/user/<account ID>/filament/base/`; see [[Bambu Studio Internals]].

## Uninstalling

Delete the cloned repo (or `pip uninstall bambu-filament-profiles`) and the tool's data folder. Profiles you
installed stay in Bambu Studio until you delete them there (see [[Cloud Sync and Cleanup]]).
