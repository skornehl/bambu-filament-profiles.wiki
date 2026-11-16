# Bambu Studio Internals

What the tool relies on in Bambu Studio's data folder (see [[Installation]] for where it is). Observed with Bambu
Studio 2.9; Bambu does not document this format, so it can change.

## User presets

```
<data folder>/
  BambuStudio.conf             JSON; "app" → "preset_folder" is the active account folder
  system/BBL.json              version of the installed system profiles, e.g. "02.09.00.81"
  system/BBL/filament/*.json   system filament profiles (Generic PLA, …)
  user/<account ID>/filament/        presets that inherit from a system preset
  user/<account ID>/filament/base/   standalone presets ("custom root presets")
  user/default/                       presets while not logged in
```

Each preset is a `<name>.json` plus a `<name>.info`.

## Why imported profiles end up under "Generic"

Bambu Studio decides the brand of a filament by its `filament_id`: in the filament list, in the AMS, in spool
management and on the printer. A preset that **inherits** from "Generic PLA" takes over the parent's
`filament_id` (`GFL99`) when it is loaded, whatever brand its own file says. So imported or hand-made presets that
inherit from a Generic profile all show up as "Generic".

Only **standalone** presets keep their own brand. That is what Bambu Studio's own *Create filament* wizard
creates, and what this tool installs:

- `inherits` is empty and every value of the Generic base profile is written out,
- `filament_vendor` is the brand,
- `filament_id` is `P` followed by the first 7 hex characters of the MD5 of `<name>@<account ID>` (without the
  account ID when not logged in), like the wizard does. An existing standalone preset with the same name keeps
  its ID, and the tool makes sure no two presets share one,
- `compatible_printers` is the target printer, and the file goes into `filament/base/`,
- `version` matches the installed system profiles (`02.09.00.81` → `2.9.0.81`).

## The `.info` file

```
sync_info =
user_id = <account ID>
setting_id =
base_id =
updated_time = <unix time>
```

- An **empty `setting_id`** means "not in the cloud yet": when logged in, Bambu Studio uploads the preset on the
  next sync and fills in the ID (e.g. `PFUS…`). An installed preset showed up in the cloud this way.
- When the tool **overwrites** an existing preset, it keeps `setting_id` and `user_id`, sets
  `sync_info = update` for synced presets and a new `updated_time`, so Bambu Studio updates the cloud copy instead
  of restoring the old one or creating a duplicate. *This behaviour is derived from how Bambu Studio treats these
  fields and has not been verified end to end yet.*

## Things Bambu Studio does not forgive

- **Unreadable presets are deleted.** Bambu Studio removes preset files it cannot parse. Keys it expects as integers
  (temperatures, fan speeds, layer counts) must not contain decimals; the tool rounds them.
- **Changes while it runs are lost.** Bambu Studio only reads presets at start and may write its state back when it
  exits. The tool therefore refuses to write while Bambu Studio runs. It recognises the process as
  `bambu-studio`, `bambustudio`, the Flatpak main thread `bambustu_main` and AppImages with "bambu" in the name
  (Linux), `bambu-studio.exe` (Windows) and `BambuStudio` (macOS).
- **Cloud deletions only happen inside Bambu Studio.** See [[Cloud Sync and Cleanup]].

## Which printers a preset is for

The tool determines the printers of an existing preset from its own `compatible_printers`, for standalone presets
from the `@<printer>` part of the name (that is what Bambu Studio uses), and for inheriting presets from the parent
in your installation. If none of these works, the printers are "unknown" and `--not-for` never selects the preset.
