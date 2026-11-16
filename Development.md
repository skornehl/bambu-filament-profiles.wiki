# Development

## Setup and tests

```bash
python -m venv .venv
.venv/bin/pip install -e '.[dev]'
.venv/bin/pytest --cov
```

The suite needs no network and never touches your real home folder: a fixture points `HOME`, `XDG_*`, `APPDATA`
and `LOCALAPPDATA` to a temporary folder. Coverage (lines and branches) must stay at 90 % or more
(`fail_under` in `pyproject.toml`); it is currently about 98 %.

Test data under `tests/fixtures/` are small unmodified excerpts from the real sources plus a fake Bambu Studio
installation; Git fetching is tested against a local repository.

## Layout

```
bfp.py                         runs the tool from the checkout
src/bambu_filament_profiles/
  cli.py                       command line
  fetch.py                     sparse, shallow Git fetching of the sources
  sources/                     one reader per source → Record objects
  matching.py                  normalising brands, materials, names; file-safe names
  merge.py                     building entries and merging values by priority
  generate.py                  slim profile per entry, P1S checks, expanding to standalone presets
  catalog.py                   whole build, catalog files (BUILD.json, INDEX.md, REPORT.md)
  install.py                   finding Bambu Studio, user presets, install, backup, cleanup
  appmodel.py, webapp.py       companion app (logic and local HTTP server)
  web/index.html               companion app UI (single file, no build step)
manual/                        own values (TOML)
tests/                         pytest suite and fixtures
```

## CI

GitHub Actions (`.github/workflows/tests.yml`) runs the tests on Ubuntu and Windows with Python 3.11 and 3.13,
plus a **live** job that runs a real `bfp update` and `bfp list` against the upstream sources. It runs on every
push to `main`, on pull requests, weekly (Monday morning) and on demand, so changes in the sources show up even
without a commit.

## Workflow and releases

- Branch `<type>/<slug>`, Conventional Commits, pull request with coverage before/after; never push to `main`.
- Merge when CI is green.
- Bump the version in `pyproject.toml` and `src/bambu_filament_profiles/__init__.py`, then create a GitHub release
  `vX.Y.Z` on the merge commit.

## Adding a source

1. Add a `Source` to `SOURCES` in `fetch.py` (URL, license, sparse paths, description).
2. Write `sources/<name>.py` with `load(root, …, problems=None) -> list[Record]`: values under Bambu Studio key
   names (or the `_bed*` helper keys), unreadable files reported through `skip(problems, path, exc)`.
3. Register it in `LOADERS` (`catalog.py`), in `PRIORITY` / `MASTER_PRIORITY` / `SOURCE_ORDER` (`merge.py`) and in
   `SOURCE_LABELS` (`generate.py`).
4. Add a small fixture, tests, and a line in `THIRD_PARTY.md` and the README.

## Changing the catalog layout

Bump `CATALOG_FORMAT` in `catalog.py`. Catalogs with an older `format` in `BUILD.json` are rebuilt automatically on
the next run (for the default location) or reported (for `--profiles` elsewhere).
