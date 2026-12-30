# Changelog

<!-- do not remove -->

## 1.14.1

### Removed

- Remove seven unused lookup tables and NetCDF test files from the package data, shrinking the wheel from 3.56 MB to 0.83 MB

## 1.14.0

### New Features

- New handler: JAEA, Fukushima marine monitoring from six organisations, as of October 2026, superseding the TEPCO handler, whose module `marisco.handlers.tepco` is removed ([#111](https://github.com/franckalbinet/marisco/pull/111)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Update the nuclide lookup table from the 2026-12-22 MARIS export ([#110](https://github.com/franckalbinet/marisco/pull/110)), thanks to [@franckalbinet](https://github.com/franckalbinet)


## 1.13.1

### New Features

- New handler: NCC, Norwegian Coastal Current 2012 (I-129, U-236 and U-238 seawater) ([#106](https://github.com/franckalbinet/marisco/issues/106), [#107](https://github.com/franckalbinet/marisco/pull/107)), thanks to [@M-Makoto-M](https://github.com/M-Makoto-M)
- New handler: MFRI, survey B12-2024 around Iceland (I-129, U-236 and U-238 seawater) ([#104](https://github.com/franckalbinet/marisco/issues/104), [#105](https://github.com/franckalbinet/marisco/pull/105)), thanks to [@M-Makoto-M](https://github.com/M-Makoto-M)


## 1.13.0

### New Features

- New handler: BATS/BVAL 2019 (I-129, U-236 and U-238 seawater) ([#100](https://github.com/franckalbinet/marisco/issues/100), [#101](https://github.com/franckalbinet/marisco/pull/101)), thanks to [@M-Makoto-M](https://github.com/M-Makoto-M)
- Replace nbdev with fastship across the docs ([#99](https://github.com/franckalbinet/marisco/pull/99)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Move the version to pyproject.toml ([#98](https://github.com/franckalbinet/marisco/pull/98)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Track .gitattributes for fastship's notebook merge and diff drivers ([#97](https://github.com/franckalbinet/marisco/pull/97)), thanks to [@franckalbinet](https://github.com/franckalbinet)

### Bug Fixes

- Restore the export directives in the marisco-export notebook ([#103](https://github.com/franckalbinet/marisco/pull/103)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Leave Excel lock files out of the package ([#96](https://github.com/franckalbinet/marisco/pull/96)), thanks to [@franckalbinet](https://github.com/franckalbinet)


## 1.12.1

### New Features

- Add a how-to on releasing marisco with fastship ([#95](https://github.com/franckalbinet/marisco/pull/95)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Move marisco to fastship: export, tests, docs site, CI and Pages ([#94](https://github.com/franckalbinet/marisco/pull/94)), thanks to [@franckalbinet](https://github.com/franckalbinet)
- Fram Strait: move FS2024 to Zenodo record 23111574 (adds U-236 and U-238) ([#91](https://github.com/franckalbinet/marisco/pull/91)), thanks to [@franckalbinet](https://github.com/franckalbinet)


## 1.12.0

### Breaking Changes

- Track new TITANICA Zenodo records against encoded datasets ([#86](https://github.com/franckalbinet/marisco/issues/86))

### New Features

- Track new TITANICA Zenodo records against encoded datasets ([#86](https://github.com/franckalbinet/marisco/issues/86))
- Remove dead code and unused imports ([#73](https://github.com/franckalbinet/marisco/issues/73))


## 1.11.1

### Breaking Changes

- `Transformer` accepts only a dict of DataFrames keyed by group name. It no longer accepts a single DataFrame, and `tfm.df` and `tfm.is_single_df` are removed. To process a flat table, load it as one group, such as `{'RAW': df}`, and split it into MARIS groups before encoding, as `geotraces` does ([#70](https://github.com/franckalbinet/marisco/issues/70))

### Bugs Squashed

- `PerGroupCB` callbacks fail when `Transformer` holds a single DataFrame ([#70](https://github.com/franckalbinet/marisco/issues/70))
- `NetCDFEncoder` checks that every group name is in `NC_GROUPS` before it writes any file. Before, an unknown name raised a bare `KeyError` partway through encoding and left a partial file ([#70](https://github.com/franckalbinet/marisco/issues/70))
- `geotraces.load_data` reads the file it is given. Before, it ignored its `fname` argument and read `fname_in`


## 1.11.0

### Breaking Changes

- NetCDF template: `smp_id` is removed and `profile_id` ("Data provider profile ID") is added. `id_provider` is now "Data provider sample ID". The depth variables use the CF standard names `depth` and `sea_floor_depth_below_sea_surface`
- Handler callbacks that shared a name with a `marisco.callbacks` callback are renamed: `ParseHelcomTimeCB` and `AddHelcomSampleIDCB` in `helcom`, `ParseOsparTimeCB` and `AddOsparSampleIDCB` in `ospar`, `AddGeotracesSampleIDCB` in `geotraces`, and `CastSampleIDCB` in `maris_legacy` ([#82](https://github.com/franckalbinet/marisco/issues/82))
- `maris_legacy` no longer exports `fname_in`

### New Features

- `fram_strait` documents its curation for the data provider: a curation summary, per-cruise statistics and a "What the pipeline drops" section ([#81](https://github.com/franckalbinet/marisco/issues/81))
- Reference page listing every callback in `marisco.callbacks` and in each handler ([#82](https://github.com/franckalbinet/marisco/issues/82))
- The field-definition summary table is generated from `NC_CSV` and the NetCDF template

### Bugs Squashed

- `maris_legacy` exports `encode` again. `marisco-ingest maris_legacy` failed in 1.9.8 and 1.10.0 ([#81](https://github.com/franckalbinet/marisco/issues/81))
- NetCDF template: "seal level" is corrected to "sea level"


## 1.10.0

### Breaking Changes

- `metadata`: `ZoteroClient.get_item` is replaced by `fetch_zotero(item_id, lib_id, api_key)`, and `itemId` by `ZoteroCB(item_id)`. `INISClient.doi` and `INISClient.url` are properties. `fetch_inis` returns `None` on HTTP 404 and raises `OSError` on other non-200 statuses ([#76](https://github.com/franckalbinet/marisco/issues/76))
- `callbacks`: `Transformer` no longer takes `custom_maps`, and `CompareDfsAndTfmCB` is removed ([#76](https://github.com/franckalbinet/marisco/issues/76), [#72](https://github.com/franckalbinet/marisco/issues/72))
- `match`: `make_lut` and `make_lut_from` no longer take `cache_tag` ([#69](https://github.com/franckalbinet/marisco/issues/69)). `fix_lut` warns with `warnings.warn` instead of printing ([#76](https://github.com/franckalbinet/marisco/issues/76)). `fuzzy_merge` raises `ValueError` when its tables share a column name or a match column has a missing value ([#71](https://github.com/franckalbinet/marisco/issues/71))
- `configs`: `cache_path` is removed
- `helcom` and `maris_legacy` no longer turn off all warnings when imported

### New Features

- `fuzzy_merge` is about 5 times faster ([#75](https://github.com/franckalbinet/marisco/issues/75))

### Bugs Squashed

- Fix small defects in the api notebooks ([#72](https://github.com/franckalbinet/marisco/issues/72))
- `maris_legacy` no longer fails with `KeyError: 'SMP_ID_PROVIDER'` on datasets without provider sample ids


## 1.9.8

### Bugs Squashed

- INIS and Zotero clients hide fetch errors ([#68](https://github.com/franckalbinet/marisco/issues/68))


## 1.9.7

### New Features

- Use an SPDX license expression and drop missing files from MANIFEST.in ([#67](https://github.com/franckalbinet/marisco/issues/67))
- Show MARIS data team callouts as notes, distinct from data provider callouts ([#66](https://github.com/franckalbinet/marisco/issues/66))


## 1.9.6

### Bugs Squashed

- [Packaging] Wheel omits marisco.cli and several handlers ([#65](https://github.com/franckalbinet/marisco/issues/65))


## 1.9.5

### New Features

- LowerStripNameCB accepts grps, and lut_from skips missing values ([#64](https://github.com/franckalbinet/marisco/issues/64))
- Add an 'Under review' handler status that marisco-ingest runs with a note ([#63](https://github.com/franckalbinet/marisco/issues/63))
- Define each handler's callback pipeline once with get_cbs() ([#62](https://github.com/franckalbinet/marisco/issues/62))
- [OSPAR] Migrate handler to fuzzy-match nomenclature reconciliation and HELCOM style ([#61](https://github.com/franckalbinet/marisco/issues/61))

### Bugs Squashed

- [GEOTRACES] encode() fails because RemapCB no longer accepts fn_lut ([#60](https://github.com/franckalbinet/marisco/issues/60))
- [HELCOM] encode() writes only 10 random records per sample type ([#59](https://github.com/franckalbinet/marisco/issues/59))


## 1.9.4

### Bugs Squashed

- [FRAM STRAIT] Cells exported twice, and export fails with nbdev < 3.3 ([#58](https://github.com/franckalbinet/marisco/issues/58))


## 1.9.3

### New Features

- Extend Fram Strait handler to 2020-2021 records and multi-lab (ETH + VERA) measurements ([#57](https://github.com/franckalbinet/marisco/issues/57))


## 1.9.2

### New Features

- [FRAM STRAIT] Extend fram strait handler data coverage to 2002-2025 ([#56](https://github.com/franckalbinet/marisco/issues/56))


## 1.9.1

### New Features

- Improve doc layout and make docstrings consistent ([#55](https://github.com/franckalbinet/marisco/issues/55))


## 1.9.0

### Breaking Changes

- Rebuild CLI tools on the unified handler interface ([#52](https://github.com/franckalbinet/marisco/issues/52))
- Unify handler interface (encode signature, status, docstring) ([#51](https://github.com/franckalbinet/marisco/issues/51))

### New Features

- Update README Quick start and Documentation sections ([#53](https://github.com/franckalbinet/marisco/issues/53))


## 1.8.1

### New Features

- Remove redundant `grps` declarations on single-group PerGroupCB handlers, and document that it's optional ([#50](https://github.com/franckalbinet/marisco/issues/50))

### Bugs Squashed

- Testing multiple labels ([#49](https://github.com/franckalbinet/marisco/issues/49))


## 1.8.0

### New Features

- `fram_strait2025` handler: add detection limit (MDC) to the ingestion pipeline
- Add `data/` folder with example MARIS inputs (NetCDF + CSV) pending a proper INIS file-sharing mechanism
- Add how-to guide for opening and reading marisco-generated NetCDF4 files
- Show first rows of the MARIS CSV ready for MARIS DB import; clarify callout boxes to data provider and make LAB id assignment more explicit

### Bugs Squashed

- Fix U-238 conversion (ppb → atoms/kg) in the `jois` handler
- Revert HELCOM handler to running with all data instead of sub-sampled

## [1.7.0] - 2026-07-27

### Added
- `fram_strait2025` handler: ingests the FS2025 I-129 seawater record from Zenodo into MARIS-standard NetCDF4

## [1.6.1] - 2026-07-15

### Fixed
- `AddSampleIDCB`: whole-number float provider IDs (e.g. `289.0`) are cast to `Int64` before stringification, so `SMP_ID_PROVIDER` reads `"289"` instead of `"289.0"`

## [1.6.0] - 2026-07-02

  ### Changed
  - Refactored `netcdf2csv` module into a simpler, cleaner `nc2csv` module
  - Removed obsolete modules and fixed downstream implications across handlers

## [1.5.0] - 2026-06-29

### Added
- `jois` handler: ingests four years (2021–2024) of JOIS seawater radionuclide measurements (I-129, U-236, U-238, U-236/U-238) from the Beaufort Sea (CCGS Louis St. Laurent expeditions)
  - `load_data`: fetches ZIP archives from Zenodo, normalises column names, applies scale factors, and concatenates all years into a single `SEAWATER` DataFrame
  - `norm_cols` / `extract_scales` / `apply_scales`: scale-factor helpers handling inconsistent `( x 10^N)` suffixes across years
  - `RenameNucColsCB`: aligns `U238_ppb` and `U236_U238` column names to `{Nuclide}_{Unit}` pattern before melting
  - `RenameColsCB`: maps provider CTD columns to MARIS standard names (`LAT`, `LON`, `SMP_DEPTH`, `TEMP`, `SAL`, etc.)
  - `ParseDateTimeCB`: combines separate `Date` and `Time` columns into a single `TIME` column
  - `MeltJOISCB`: reshapes wide nuclide columns to long format with `NUCLIDE`, `UNIT`, `VALUE`, `UNC`
  - `ConvertU238CB`: converts U-238 from ppb to atoms/kg using Avogadro's number and U-238 molar mass
  - `encode`: full pipeline entry point writing standardised data to NetCDF4

## [1.4.3] - 2026-06-26

### Added
- `DataLoader`: loads the MARIS global dump CSV, filters by `ref_id`, and returns one DataFrame per sample type (`BIOTA`, `SEAWATER`, `SEDIMENT`, `SUSPENDED_MATTER`)
- `CastStationToStringCB`: coerces the `STATION` column to VLEN string and fills missing values with empty string
- `DropNAColumnsCB`: removes columns that are entirely `NaN` or all-zero (MARIS "Not Available" sentinel)
- `AddSampleIDCB`: casts `SMP_ID` to `int` and `SMP_ID_PROVIDER` to variable-length string

### Changed
- `maris_legacy` handler fully migrated to the current callback API (`RenameColumnsCB`, `RemapCB`, `PerGroupCB`, `SanitizeLonLatCB`, `ParseTimeCB`, `EncodeTimeCB`)
- Handler notebook restructured as a step-by-step documentation guide (column selection → type casting → NA dropping → DL remapping → time encoding → coordinate sanitization → NetCDF encoding)
- MARIS Legacy handler status updated to ✅ Active in README

## [1.4.2] - 2026-06-24

### Fixed
- `BboxCB`: correct Shapely `bounds` unpacking order (`lon_min, lat_min, lon_max, lat_max`); previously `lat_min`/`lon_max` were swapped, producing wrong bounding-box attributes in generated NetCDF files (reported by @tabascojijii in PR #42)

## [1.4.1] - 2026-06-24

### Changed
- Improved "Write a new handler" how-to: getting-started guidance and column naming conventions
- Fixed missing/mistyped nbdev directives
- Removed leftover code and stale documentation
- General README and how-to refinements

## [1.4.0] - 2026-06-23

  ### Added
  - `fuzzy_merge`: brute-force Levenshtein (or custom) matching between provider and MARIS reference
  DataFrames
  - `fix_lut`: apply expert overrides on top of fuzzy matches, with a stderr warning for unknown
  targets
  - `lut_from` / `uniq_across_dfs`: build source LUTs from unique column values across group
  DataFrames
  - `make_lut` / `make_lut_from`: lazy factory functions that defer the full match-and-fix pipeline
  until runtime; integrate directly with `RemapCB`

  ### Changed
  - HELCOM handler fully refactored to the new matching API (`make_lut`, `make_lut_from`, `RemapCB`)
  - OSPAR, TEPCO, and MARIS Legacy handlers temporarily muted (`#| eval: false`) pending migration
  to the new API

  ### Removed
  - `Remapper` class: replaced by the `fuzzy_merge` / `fix_lut` / `make_lut` / `make_lut_from`
  workflow

## [1.3.0] - 2026-06-18

### Changed
- `NetCDFEncoder` methods renamed for consistency and brevity: `copy_global_attributes` → `copy_global_attrs`, `copy_dimensions` → `copy_dims`, `process_groups` → `process_grps`, `process_group` → `process_grp`, `copy_variables` → `copy_vars`, `copy_variable` → `copy_var`, `copy_variable_attributes` → `copy_var_attrs`, `_get_variable_type` → `var_type`, `_create_netcdf_variable` → `create_var`, `_populate_variable_data` → `fill_var`, `sanitize_if_enum_and_nan` → `fillna_enum`
- `retrieve_all_cols(dtypes=NC_DTYPES)` replaced by `all_cols` read-only property
- All `NetCDFEncoder` methods now carry docstrings and inline parameter docs (fastcore.docments style)
- Module docstring updated to reflect its role: handler-curated DataFrames → MARIS NetCDF

### Removed
- `_create_and_copy_variable` internal helper (logic inlined into `copy_var`)

## [1.2.1] - 2026-06-18

### Changed
- `Callback`: added explicit `__init__` so subclasses inherit cleanly without needing `super()`
- `PerGroupCB`: added `__init__(grps=None)` with inline parameter docs; `each_grp` promoted to a `@patch` method with a docstring so it appears in generated API docs
- `RenameColumnsCB`: now performs column selection *and* renaming in one pass — only columns listed in `renaming_rules` survive (replaces the separate `SelectColumnsCB` step)
- `callbacks` module: expanded test coverage and reorganised documentation sections (Foundation, Cleaning & validation, Value mapping, Schema alignment, Comparison & audit, Time)

### Removed
- `SelectColumnsCB`: folded into `RenameColumnsCB`; `maris_legacy` handler updated accordingly

## [1.2.0] - 2026-06-17

### Added
- `INISClient`: lightweight client to fetch bibliographic metadata from the IAEA INIS InvenioRDM API
- `InisCB`: callback that populates `id`, `title`, `summary`, `creator_name`, `references` (DOI), and `metadata_link` (URL) global attributes from an INIS record
- `fetch_inis` / `find_curl`: helpers to retrieve INIS records via curl

### Changed
- `ZoteroClient` (formerly `ZoteroItem`): refactored to use `@property` accessors (`title`, `summary`, `creator_name`) defined in the class body rather than separate `@patch` cells
- `ZoteroCB`: updated to use the new `ZoteroClient` API

### Contributors
- Takahito Tsujii — initial INIS integration (PR)

## [1.1.0] - 2026-06-16

Initial public release with `bundle-luts` refactoring, standalone LUT file, and direct install without `maris_init`.
