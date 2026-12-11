# Changelog

Notable changes to the RadiusOS content library. Each component is versioned and released on its own by git tag (`field-library-vN`, `fuse-rules-vN`, `term-expansion-vN`, `clu-commands-vN`, `abbreviations-vN`). See [README → Manifests, versions and releases](README.md#manifests-versions-and-releases).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Repository

- Added `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `SECURITY.md` and a pull request template.
- Documented the abbreviations component in the README and CONTRIBUTING, and added abbreviations, term expansions and CLU commands to the pull request template.

## [field-library-v18] - 2026-12-12

### Added

- **Added fields:** 28 spine `*_level` fields (`c1_c2_level` … `s4_s5_level`), each with six spellings of its level (`l2-l3`, `l2-l3 level`, `l2-3`, `l2-3 level`, `l2 l3`, `l2/l3`). `osseous_structures` absorbs all 28; `spine` lists the same terms in a new order.
- **Modality-limited terms:** a term in `terms` may be `{ "term": "meniscal tear", "only": ["MR"] }`. It competes only in reports whose template is one of the listed modalities (`US`, `MR`, `CT`, `XR`, `NM`, `IR`); an unknown modality keeps every term. A plain string still applies to every modality. v18 itself holds no limited term; RadiusOS builds before 1.8.188 reject a file that does.
- 94 → 122 fields; 10,845 → 11,013 terms. Roles unchanged (8).
- Manifest: `field-library-v17` serves RadiusOS 0.0 – 1.8.187 and `field-library-v18` serves 1.8.188 – 1.8.

## [abbreviations-v1] - 2026-12-08

### Added

- First release of the abbreviations list (`abbreviations/abbreviations.json`, `version` 1): 115 short forms, each with the full wording it expands into.
- `manifests/abbreviations_manifest.json`: `abbreviations-v1` for RadiusOS 1.0 – 1.8.

## [field-library-v17] - 2026-12-03

### Changed

- **Added fields:** `neck`, `side`.
- **Removed fields:** `complications`, `consent_and_sedation`, `contrast`, `estimated_blood_loss`, `lines_and_tubes`, `peripheral_arteries`, `postsurgical_changes`, `procedure`, `soft_tissues_of_the_neck`.
- **Added `role`:** `header` on `history`, `technique`, `comparison`, `limitations`, `side`; `closing` on `impression`, `recommendation`, `critical_result_communication`; every other field is a finding. RadiusOS compares sentence placement between finding sections only.
- **Added terms:** `hyperinflation`, `tortuous and calcified aorta`, `pre-PAE`, `history`, `[History]:`; `silicone granuloma` → `silicone breast granuloma`; `accessary`/`abberant artery` → `accessory`/`aberrant artery`.
- **Absorption:** `mediastinum` now absorbs `thoracic_aorta_and_great_vessels` and `pulmonary_arteries` (previously the vascular container).
- 101 → 94 fields; 11,389 → 10,845 terms.
- Removed duplicate `field_library.json` copies uploaded by mistake to the repo root and to `fuse-rules/`.
- Manifest now serves `field-library-v17` for RadiusOS 0.0 – 1.8.

## [term-expansion-v1] - 2026-11-19

### Added

- First release of the default term table (`term-expansion/term_expansion.json`, `version` 1): 245 dictated terms, each with the wording it expands into report sections — Findings rows routed to field-library labels and optional Impressions & Recommendations text. The file is read-only to the app's users; a release replaces their copy whole.
- `manifests/term_expansion_manifest.json`: `term-expansion-v1` for RadiusOS 1.0 – 1.8.

## [clu-commands-v1] - 2026-11-19

### Added

- First release of the built-in commands' names & wording (`clu-commands/clu_commands.json`, `version` 1): the 6 built-in slash commands (`calc`, `edu`, `diff`, `or`, `cme`, `ci`) with label, description, usage and spoken names, and the names of the 10 radiology calculators. The file is read-only to the app's users; it names and presents — it cannot add a command or calculator, and every built-in command id & calculator key appears exactly once.
- `manifests/clu_commands_manifest.json`: `clu-commands-v1` for RadiusOS 1.0 – 1.8.

## [fuse-rules-v2] - 2026-11-18

- FUSE rules v2 (`fuse-rules/fuse_rules.json`, `version` 2, content stamp `2026.11.18`): 13 rules, 125 recommendation rows, for RadiusOS 1.8; new rules `lung_rads_category` and `thoracic_aorta`. See the [release notes](https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/fuse-rules-v2).

## [fuse-rules-v1] - 2026-11-11

### Added

- First release of FUSE clinical-insight rules (`fuse-rules/fuse_rules.json`, `version` 1, content stamp `2026.11.06b`). Status: **DRAFT**, pending radiologist review.
- 11 rules: `endometrium`, `ovarian_cyst` (O-RADS US), `lung_rads` (Lung-RADS v2022), `fleischner` (Fleischner 2017), `pancreatic_cyst`, `adrenal_nodule`, `thyroid_incidental_ct_mr` (ACR incidental findings), `ti_rads` (TI-RADS 2017), `renal_cyst_bosniak` (Bosniak v2019), `aaa` (SVS 2018), `gallbladder_polyp` (SRU 2022).
- `shared_context` for `menopause`, `age`, `exam` and `risk`.
- `fuse-rules/fuse_rules.schema.json`: JSON Schema (draft 2020-12) editor aid.
- `manifests/fuse_rules_manifest.json`: `fuse-rules-v1` for RadiusOS 1.8.

## [field-library-v10] - 2026-10-16

### Changed

- Split `thyroid_and_parathyroid` into `thyroid` and `parathyroid_glands` (100 → 101 fields).
- Expanded vocabulary from 2,944 to 11,389 terms.
- Manifest now serves `field-library-v10` for RadiusOS 0.0 – 1.8.

## [field-library-v9] - 2026-10-08

### Added

- First tagged field library (`version` 9): 100 fields, 2,944 terms.
- `manifests/field_library_manifest.json`: `field-library-v9` for RadiusOS 0.0 – 1.8.

### Changed

- Moved the modality folders under `templates/`. Added the merged CT set (`templates/CT/_Merged/`) and the import log (`templates/_organize_report.csv`). Promoted from `dev` to `main` via PR #1.

[Unreleased]: https://github.com/azmatzuberi/RadiusOS-Library/compare/field-library-v18...HEAD
[field-library-v18]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/field-library-v18
[abbreviations-v1]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/abbreviations-v1
[field-library-v17]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/field-library-v17
[term-expansion-v1]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/term-expansion-v1
[clu-commands-v1]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/clu-commands-v1
[fuse-rules-v2]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/fuse-rules-v2
[fuse-rules-v1]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/fuse-rules-v1
[field-library-v10]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/field-library-v10
[field-library-v9]: https://github.com/azmatzuberi/RadiusOS-Library/releases/tag/field-library-v9
