# bambu-filament-profiles

Filament profiles for **Bambu Studio**, sorted by **brand** instead of ending up under "Generic", built from open
filament databases on your own computer and installed into your local Bambu Studio installation.

Target printer: **Bambu Lab P1S with a 0.4 mm nozzle**. Runs on Linux (including the Flatpak), Windows and macOS.

## What it does

1. **Fetches** open filament databases (OrcaSlicer filament library, Open Filament Database, PrusaSlicer templates,
   SpoolmanDB, Cura materials, Bambu Studio's own Generic profiles) in their newest state.
2. **Matches and merges** them per brand, material and product, checks the values against the limits of the P1S
   and builds a catalog of about 2,500 profiles. Nothing generated is shipped in the repo, so nothing goes stale.
3. **Installs** the profiles you pick as *standalone* presets, which is why Bambu Studio shows them under their real
   brand in the filament list, the AMS and spool management.
4. **Cleans up** your existing filament presets: find what is filed under "Generic" or made for other printers,
   delete local ones, and get a checklist for cloud ones.

## Quick start

```bash
git clone https://github.com/skornehl/bambu-filament-profiles.git
cd bambu-filament-profiles
python3 bfp.py app
```

Needs Python 3.11+ and Git. The first run fetches the sources and builds the catalog (about 15 seconds,
a bit over 100 MB). On Windows use `py` instead of `python3`.

## Pages

| Page | What you find there |
|---|---|
| [[Installation]] | Requirements, where files live, updating the tool |
| [[Companion App]] | The browser app: search, details, install, clean up |
| [[Command Line]] | Every command and option |
| [[How Profiles Are Built]] | Sources, matching, priorities, P1S checks, catalog files |
| [[Bambu Studio Internals]] | Why "Generic" happens, standalone presets, `filament_id`, `.info` files |
| [[Cloud Sync and Cleanup]] | Cloud upload, the preset limit, deleting cloud presets, backups |
| [[Own Values]] | Overriding values with your own TOML files |
| [[Troubleshooting]] | Common messages and what to do |
| [[Development]] | Tests, CI, releases, adding a source |

## Safety net in short

- Nothing is written into Bambu Studio without a selection and a confirmation; `--dry-run` shows the plan first.
- A ZIP backup of your whole filament folder is made before every write.
- Existing presets with the same name are never overwritten silently.
- The tool refuses to write while Bambu Studio is running.
- Cloud-synced presets are never deleted locally (Bambu Studio would bring them back).
