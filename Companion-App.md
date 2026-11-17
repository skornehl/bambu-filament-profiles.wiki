# Companion App

```bash
python3 bfp.py app
```

Starts a small web server on this computer only and opens the app in your browser
(`http://127.0.0.1:8765`, or a free port if 8765 is taken). Stop it with **Quit** in the app or Ctrl+C in the
terminal. If there is no catalog yet, it is built first (see [[Installation]]).

| Option | Default | Meaning |
|---|---|---|
| `--port` | `8765` | port on 127.0.0.1; a taken port falls back to a free one |
| `--data-dir` | found automatically | Bambu Studio data folder |
| `--backup-dir` | `<data folder>/backups` | where backups go |
| `--profiles` | `<data folder>/profiles` | catalog to use |
| `--no-browser` | off | only print the address |

## Header

- **Installation** (only shown when several are found) and **User**: the Bambu Studio account folder to work on.
  The one active in Bambu Studio is marked "(active)" and preselected.
- **Badge**: "Bambu Studio closed" or "Bambu Studio is running: please close it". It is refreshed every five
  seconds; while Bambu Studio runs, Install and Delete are disabled.
- **Profiles from …**: when the catalog was built.
- **Update profiles**: fetches the newest sources and rebuilds the catalog. This only touches the tool's own data
  folder, never Bambu Studio. It takes a few seconds; a second click while it runs is refused.
- **Reload** re-reads everything, **Quit** stops the app.

## Find profiles

- **Search** across brand, material and product. Every word must match: `sunlu matte` finds SUNLU PLA Matte.
- Filter by **brand** and **material**, optionally **hide installed** ones. The table shows the first 400 matches.
- **Values from** shows which sources contributed values to a profile.
- **Click a row** to see its values: nozzle (and first layer, min, max), plates, max volumetric speed, flow ratio,
  fans, density, retraction. Values marked "(inherited)" come from the Generic base profile of *your* Bambu Studio
  version; the others come from the sources.
- **Tick** profiles and press **Install…**. The dialog lists
  - **New**: will be written,
  - **Already present with different content**: only overwritten if you tick them,
  - **unchanged**: skipped,
  - errors, e.g. a base profile your Bambu Studio version does not have.

  A backup of your filament folder is made before anything is written. Afterwards start Bambu Studio; when you
  are logged in it uploads the new profiles to the cloud.

Overwriting keeps a profile's cloud link, so Bambu Studio updates the cloud copy instead of restoring the old one.
See [[Bambu Studio Internals]].

## My profiles

Lists your own filament presets of the selected user:

| Column | Meaning |
|---|---|
| Name | preset name; "from this tool" marks presets installed by bambu-filament-profiles |
| Kind | "standalone" or "inherits &lt;parent&gt;" |
| Brand | the brand Bambu Studio files it under: the vendor of a standalone preset, "Generic", or "as &lt;parent&gt;" |
| Printers | printers it is offered for ("all", "unknown" or a short list) |
| Stored | "local" or "cloud" (synced) |

Filters: **Name contains** (every word must match), **only under "Generic"**, and **not for printer**
(e.g. `P1S 0.4`: only presets that certainly do not apply to that printer; presets whose printers cannot be
determined are left out to be safe).

- **Delete local…** deletes the ticked *local* presets (with a backup first). Cloud presets are skipped.
- **Download list for Bambu Studio** saves a Markdown checklist of the ticked presets for deleting them in
  Bambu Studio itself (see [[Cloud Sync and Cleanup]]).
- **Merge spellings…** appears when Bambu Studio would list a brand more than once ("eSUN 3D" next to "eSUN").
  Pick the spelling to keep per brand, check the preview and merge; see
  [[Cloud Sync and Cleanup#brands-under-several-spellings]].

## Security

The app only listens on 127.0.0.1. Every API call needs a random token that is created at start and embedded in
the page, the `Host` header must be `127.0.0.1:<port>` or `localhost:<port>` (against DNS rebinding), and write
actions only accept POST with JSON. Another web page open in the same browser can therefore not install or delete
anything.
