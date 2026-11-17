# Cloud Sync and Cleanup

## Cloud upload

When you are logged in, Bambu Studio uploads new user presets to the Bambu cloud on the next sync, and Bambu
Studio on your other computers gets them from there.

**The limit.** How many filament presets the cloud accepts is decided by the Bambu server; the number is not in the
program. Bambu used to state 200 filament presets, forum reports for newer versions say 100, and some accounts have
synced considerably more. Once the limit is reached, Bambu Studio reports that the number of presets cached in the
cloud has exceeded the upper limit and that new presets can only be used locally. That is why the tool never
installs everything by default: install the filaments you actually own.

## Deleting presets

Bambu Studio only remembers cloud deletions while it is running; an external tool cannot queue them. A synced
preset whose local file is deleted is downloaded again on the next start. So:

| Preset | How to delete |
|---|---|
| **cloud** (synced, `.info` has a `setting_id`) | in Bambu Studio: *File → Batch Preset Management* → Filament, tick, *Delete* |
| **local** (never synced) | `bfp cleanup … --delete-local` or *Delete local…* in the [[Companion App]] |

The tool never deletes cloud presets locally. For those it writes a checklist (`cleanup --list-file`, or
*Download list for Bambu Studio* in the app) that you tick off in *Batch Preset Management*.

## Re-sorting presets you imported earlier

Presets imported from elsewhere usually inherit from a Generic profile and therefore show up under "Generic".
A clean way to move to brand-sorted presets:

1. List them: `python3 bfp.py cleanup --generic --list-file generic.md` (or *only under "Generic"* in the app).
2. Delete the cloud ones in Bambu Studio with the checklist, the local ones with `--delete-local`.
3. Install the brands you actually use: `python3 bfp.py install --vendor SUNLU --material PLA`.

Presets for other printers can be found the same way with `--not-for "P1S 0.4"`.

## Brands under several spellings

Bambu Studio lists a brand once per spelling of `filament_vendor`. So a standalone "eSUN 3D" preset shows up next
to Bambu Studio's own "eSUN" filaments, and presets made elsewhere add variants like "Tinmorry" next to "TINMORRY".
`cleanup` lists such brands, and `cleanup --merge-brands` (or *Merge spellings…* in the [[Companion App]]) merges
them, with a dry run, a confirmation and a backup:

```bash
python3 bfp.py cleanup --merge-brands --dry-run
python3 bfp.py cleanup --merge-brands --list-file old-spellings.md
```

**Which spelling is kept:** the one Bambu Studio uses for its own filaments, otherwise the catalog's, otherwise the
one most of your presets use. In the app you can pick another one.

**What happens to a preset:** its brand changes, and if its name starts with the old spelling, the name too
("eSUN 3D PETG @…" → "eSUN PETG @…").

| Preset | What the tool does |
|---|---|
| local | renamed in place |
| cloud, name changes | a new copy under the new name is written (uploaded as new on the next sync); delete the old one in *Batch Preset Management* with the checklist |
| cloud, name stays (or only its upper/lower case changes) | updated in place, the cloud link is kept |
| new name already taken | skipped (names are compared ignoring upper/lower case, as on Windows) |

Only standalone presets carry their own brand. Presets that inherit from a Generic or Bambu profile show up under
their parent and are not changed; delete and re-install them instead (see above).

The catalog itself always uses Bambu Studio's spelling for brands Bambu Studio ships filaments for, so new installs
land under the same name. Run the merge on every computer whose Bambu Studio has local presets of its own.

## Backups

Before every write (install or delete) the tool zips the whole filament folder of the selected user into
`<data folder>/backups/filament-<user>-<YYYYMMDD-HHMMSS>.zip` (with `-2`, `-3` … if several are made in the same
second). The ZIP contains the `filament/` folder as it was.

**Restoring:** close Bambu Studio, move `user/<account ID>/filament` aside, unzip the backup into
`user/<account ID>/` and start Bambu Studio. Keep in mind that the cloud may hold newer versions of synced presets.
