# How Profiles Are Built

`bfp update` runs three steps: **fetch** the sources, **match and merge** them, **generate and check** one profile
per filament. The result is the catalog in `<data folder>/profiles`.

## 1. Fetch

Each source is cloned shallow (`--depth 1`), sparse (only the folders needed) and without file contents until
they are checked out, into `<data folder>/sources/<name>`. By default the newest commit is fetched;
`--pinned` fetches the commits from `sources.lock.json`, which records the last successful build.

| Source | License | Used for |
|---|---|---|
| [OrcaSlicer filament library](https://github.com/OrcaSlicer/OrcaSlicer/tree/main/resources/profiles/OrcaFilamentLibrary) | AGPL-3.0 | manufacturer-tuned values: temperatures, fans, cooling, max volumetric speed, flow, retraction |
| [PrusaSlicer-settings](https://github.com/prusa3d/PrusaSlicer-settings), Templates bundle | AGPL-3.0 | temperatures incl. first layer, bed, fans, density |
| [Open Filament Database](https://github.com/OpenFilamentCollective/open-filament-database) | MIT | the skeleton (brand / material / product), manufacturer ranges for nozzle and bed, density |
| [SpoolmanDB](https://github.com/Donkie/SpoolmanDB) | MIT | density, temperatures and ranges |
| [Cura fdm_materials](https://github.com/Ultimaker/fdm_materials) | CC0 | temperatures, density (1.75 mm only, colours merged) |
| [Bambu Studio](https://github.com/bambulab/BambuStudio) | AGPL-3.0 | Generic base profiles; the list of filaments Bambu Studio already ships |

Details per source:

- **OrcaSlicer**: only instantiable, non-Generic presets. If a preset exists per printer, the P1S variant wins,
  otherwise the printer-independent one. Only values set by the manufacturer layer count, not Orca's own
  `fdm_filament_*` templates.
- **PrusaSlicer**: the newest Templates bundle. Fan values only when cooling is on; max volumetric speed and flow
  ratio are ignored because they are tuned for Prusa hotends.
- **Open Filament Database**: print and bed temperature ranges, fans, max volumetric speed, density, plus the
  slicer settings for "generic" and "bambustudio". Its links to Bambu Studio and OrcaSlicer profile names help
  matching. The diameter is 1.75 mm if any size has it.
- **SpoolmanDB** and **Cura**: master data only; Cura's fan and retraction values are for Ultimaker printers and
  are not used.

Files a source cannot read (broken JSON, unexpected structure) are skipped and reported in the output, e.g.
`orca: skipped 1 unreadable files, e.g. broken.json: …`, so one upstream mistake does not stop the update.

[3dfilamentprofiles.com](https://3dfilamentprofiles.com/terms) is not a source: its terms forbid automated
access and derived data collections. Values you read there yourself can go into [[Own Values]].

## 2. Match and merge

Sources spell the same filament differently ("eSUN 3D", "esun_3d"; "PLA+", "PLA Plus"). Every record gets a
**match key**:

- **brand**: lower case, letters and digits only, a trailing "filament(s)" or "3d" removed, a few aliases
  (e.g. "Made for Prusa" → Prusament);
- **material family**: PLA, PETG, PET, PCTG, ABS, ASA, TPU, PA (incl. PA6, PA12, Nylon), PC, PP, PE, PVA, BVOH,
  HIPS, … found in the material, otherwise in the name;
- **name tokens**: the product name without brand and family, with synonyms ("carbon" → cf, "hs" → highspeed,
  "clear" → transparent) and without filler words ("filament", "1.75mm", "fiber").

The Open Filament Database is read first and forms the entries. Other records attach to an entry through the
database's links to slicer profile names, then through the match key, then to the single more specific entry of
the same brand and family ("Luminous" → "Luminous Glow"). Anything else becomes a new entry. Records without a
recognisable material are listed as *unmatched* in the report.

When sources disagree, the first one in this order wins:

| Values | Priority |
|---|---|
| density, nozzle range, bed range (manufacturer data) | own values → Open Filament Database → SpoolmanDB → OrcaSlicer → PrusaSlicer → Cura |
| everything else | own values → OrcaSlicer → PrusaSlicer → Open Filament Database → SpoolmanDB → Cura |

Temperatures that differ by more than 10 °C between sources are listed as warnings in the report.

## 3. Generate and check

**Skipped** are filaments Bambu Studio already ships a system profile for (Bambu Lab and some Polymaker, SUNLU,
Overture, eSUN products) and anything that is not 1.75 mm.

**Base profile.** Every profile inherits from the matching Generic profile of Bambu Studio; the first matching rule
wins and nothing is guessed:

| Family | Condition | Base profile |
|---|---|---|
| PLA | silk / CF or GF / high speed / other | Generic PLA Silk / Generic PLA-CF / Generic PLA High Speed / Generic PLA |
| PETG | CF or GF / HF or high speed / other | Generic PETG-CF / Generic PETG HF / Generic PETG |
| PET, CPE | | Generic PETG (PET with CF/GF: Generic PETG-CF) |
| PCTG, ABS, ASA, PC, PVA, BVOH, HIPS, PHA, EVA | | the Generic profile of that name |
| TPU, TPE, PEBA | | Generic TPU |
| PA | CF or GF / other | Generic PA-CF / Generic PA |
| PP, PE | CF / GF / other | the matching Generic variant |
| PPA | CF / GF | Generic PPA-CF / Generic PPA-GF (plain PPA has no base profile) |

**P1S limits.** Nozzle at most 300 °C, bed at most 100 °C, max volumetric speed at most 35 mm³/s.

- A filament that needs *at least* more than the limit (e.g. PEEK at the nozzle, a bed range starting above
  100 °C) is skipped. A range that only *reaches* beyond the limit is capped at the limit.
- If a source only gives a range and the inherited Generic value lies outside it, the tool uses the middle of the
  range (after capping), rounded to 5 °C, and notes this in the report.
- The first-layer nozzle temperature defaults to the nozzle temperature; a plain bed temperature is used for both
  Textured PEI and Smooth PEI / High Temp plates.
- Implausible values are dropped with a warning: density outside 0.5–3.5 g/cm³, flow ratio outside 0.7–1.3, fans
  outside 0–100 %, retraction length outside 0–10 mm, retraction speed outside 1–100 mm/s, reversed ranges.

**Brands.** If Bambu Studio ships filaments of a brand itself, the catalog uses Bambu Studio's spelling ("eSUN 3D"
from the Open Filament Database becomes "eSUN"); otherwise the spelling of the first source that has the brand,
usually the Open Filament Database.

**Names.** `<Brand> <Product> @Bambu Lab P1S 0.4 nozzle`. A product name without a material gets one ("Silk" →
"PLA Silk"). Names must work as file names because Bambu Studio stores presets as `<name>.json`: `/` becomes `-`,
quotes, `|`, `:` and similar characters are removed, `@` becomes "at". Duplicates get " (2)", " (3)" ….

**Values from.** Only sources whose values end up in the profile are credited.

## The catalog

```
profiles/
  .bambu-filament-profiles     marker: this folder belongs to the tool
  BUILD.json                   format, build time, printer, profile count, source commits, sources per profile
  INDEX.md                     all profiles by brand, with base profile and sources
  REPORT.md                    counts, error reasons, warnings, derived values, unmatched records
  <Brand>/<Material>/<Product>.json
```

The profile files are *slim*: they inherit from the Generic profile and only contain the values from the sources.
`install` and `export` expand them into standalone presets against the Generic profiles of your installed Bambu
Studio version (see [[Bambu Studio Internals]]).

`list`, `install` and `export` point out a catalog older than 30 days. A catalog built by an older version of the
tool (older `format` in `BUILD.json`) is rebuilt automatically.
