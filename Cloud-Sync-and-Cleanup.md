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

## Backups

Before every write (install or delete) the tool zips the whole filament folder of the selected user into
`<data folder>/backups/filament-<user>-<YYYYMMDD-HHMMSS>.zip` (with `-2`, `-3` … if several are made in the same
second). The ZIP contains the `filament/` folder as it was.

**Restoring:** close Bambu Studio, move `user/<account ID>/filament` aside, unzip the backup into
`user/<account ID>/` and start Bambu Studio. Keep in mind that the cloud may hold newer versions of synced presets.
