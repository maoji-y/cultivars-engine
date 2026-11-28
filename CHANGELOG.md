# Changelog

All notable changes to cultivars-engine will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The engine is in its `0.0.x` series: `_core` and `_internals` are private and
may change in any release, so every entry that renames, moves or removes a
name is listed under Changed or Removed, whether or not the name is public.
Each cultivars release pins one engine release exactly; the pairing is
recorded at the top of each entry.

## [Unreleased]

## [0.0.4] - 2026-11-28

Pinned by cultivars 1.0.0a7.

### Added

- `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `ACCESSIBILITY.md`,
  `ROADMAP.md` and `CITATION.cff` for this repository. Until now they were
  empty placeholders.
- Logo and banner artwork for the engine under `assets/`, with a variant
  for dark backgrounds.
- A pull request template, and an issue chooser that sends reports about
  public models to cultivars.

### Changed

- The package metadata describes the engine: `description` and `keywords`
  in `pyproject.toml`, and `__description__` and `__summary__` in
  `__about__.py`, which were cultivars' text or empty.
- CI: the workflows copied from cultivars are repointed to this package.
  The test workflow runs the docstring examples on Python 3.12 to 3.14,
  the analysis workflow reads `src/cultivars_engine`, and the release
  workflows look for `cultivars_engine-*` artifacts. cultivars' conda and
  feedstock jobs are removed from the release workflow.

### Removed

- The `fedfred` and `matplotlib` requirements. The engine imports
  neither. cultivars received `fedfred` through this package, so a
  cultivars release that pins this engine obtains it elsewhere.

### Fixed

- `_VectorResult.nobs` is annotated `int`. It was annotated `float` and
  has always held an `int` (#142).
- `*.pxd` is marked binary in `.gitattributes` and `assets/` is excluded
  from the pre-commit hooks, so the whitespace hooks no longer rewrite the
  Pixelmator sources as text.
- Docstrings name `cultivars_engine._core` and
  `cultivars_engine._internals` where 173 references across 26 files
  still said `cultivars.engine._core` and `cultivars.engine._internals`,
  and the `# filepath:` header of every source file gives its real path.
- Docstring examples match what the split package prints and imports:
  tracebacks name `cultivars_engine.exceptions`, `SummaryTable.__module__`
  is `cultivars_engine.summary`, and examples import from
  `cultivars_engine`. Seventeen examples that failed now pass.
- The package docstring of `cultivars_engine` describes the engine. It
  was cultivars' own.

## [0.0.3] - 2026-11-23

Pinned by cultivars 1.0.0a6.

### Changed

- `_core` and `_internals` are top-level subpackages. Import
  `cultivars_engine._core` and `cultivars_engine._internals` where 0.0.2
  had `cultivars_engine.engine._core` and
  `cultivars_engine.engine._internals`.
- `cultivars_engine.summary` and `cultivars_engine.typing` import from the
  new locations. Their public names are unchanged.

### Removed

- The `cultivars_engine.engine` subpackage.

### Fixed

- `cultivars_engine.__all__` lists the five modules the distribution
  ships: `_core`, `_internals`, `exceptions`, `summary` and `typing`. In
  0.0.1 and 0.0.2 it also listed `bayes`, `data`, `diagnostics`,
  `experimental`, `forecast`, `multivariate`, `spectral`, `state_space`
  and `univariate`, which belong to cultivars and are not in this package,
  so `from cultivars_engine import *` raised `AttributeError`.

## [0.0.2] - 2026-11-23

Not pinned by any cultivars release.

### Removed

- The `ns-sdn==1.0.0a1` requirement. The engine does not import `ns-sdn`.

## [0.0.1] - 2026-11-23

Not pinned by any cultivars release.

### Added

- First release. The private engine of cultivars, extracted from the
  `cultivars.engine` subpackage as it stood after cultivars 1.0.0a5, as a
  separate distribution with the import name `cultivars_engine`:
  `engine._core` (numerical primitives) and `engine._internals` (model
  machinery).
- `cultivars_engine.exceptions`, `cultivars_engine.summary` and
  `cultivars_engine.typing`, the three public modules that cultivars
  re-exports under `cultivars.exceptions`, `cultivars.summary` and
  `cultivars.typing`.
- `pandas` and `polars` extras for the dataframe conversions.
