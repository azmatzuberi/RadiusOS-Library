# Field library roles and the v17 release

RadiusOS's consistency check now compares sentence placement between **finding** sections only. A
sentence may rightly sit in a finding section, the impression or the recommendations, so a placement
question involving a closing or header section is noise. The field library says which sections are which
through a new per-field `role`. This guide adds the roles, releases them as `field-library-v17`, and gates
the release to the RadiusOS version that understands them.

Companion guides: `radiusmd-frontend/docs/consistency-check/routing-check-finding-scope-guide.md` (how the
app reads `role`, migrates user copies, and ships an identical v17) and
`radiusmd-backend/docs/routing-check-finding-scope.md` (the checker prompt and the upload's discard).
Process: [CONTRIBUTING.md](../CONTRIBUTING.md).

**Out of scope:** terms, labels, header aliases and normal wording; any other library.

## The `role` property

| Value | Meaning | Fields in v17 |
| :-- | :-- | :-- |
| `finding` (or absent) | A body section; placement within these is compared | every field not listed below |
| `header` | Study context ahead of the findings | `history`, `technique`, `comparison`, `limitations`, `side` |
| `closing` | Conclusions after the findings | `impression`, `recommendation`, `critical_result_communication` |

- Optional. Absent means `finding`, so only the eight fields above carry it.
- An absorbed field shares its container's role: `technique` absorbs `side` & `limitations` (header),
  `impression` absorbs `recommendation` & `critical_result_communication` (closing). RadiusOS's validator
  refuses a mismatch.
- RadiusOS fills a role into a user's copy of a field that lacks one when it migrates to v17, and never
  overwrites a role the user set.

## Steps

### 1. Edit `field-library/field_library.json` on `dev`

- Add `"role"` to the eight fields above, after `headerAliases` (or `label` when a field has none), with
  the file's 2-space indent.
- Set `"version": 17`.
- Everything else stays as the dev copy holds it.

### 2. Validate

- JSON parses: the one-liner in [README → Validating changes](../README.md#validating-changes).
- RadiusOS's `validateFieldLibraryConfig` (`radiusmd-frontend/modules/liveTemplates/config.js`) passes.
  Today's validator ignores `role` (it checks unknown keys only on partial overrides); the frontend
  guide's step 1 makes it check the values and the absorption rule.

### 3. Docs, in place

| File | Change |
| :-- | :-- |
| `README.md` → Field library | `role` row in the property table; the example unchanged |
| `CONTRIBUTING.md` → Editing the field library | `role` values, absent means finding, an absorbed field shares its container's role |
| `CHANGELOG.md` → Unreleased | the field-library heading reads `version` 17; list the roles beside the field removals & additions already recorded there |

### 4. Radiologist sign-off

v17 also releases every dev-copy change since v10, including the removal of `procedure`,
`consent_and_sedation`, `estimated_blood_loss`, `complications`, `contrast`, `lines_and_tubes`,
`postsurgical_changes`, `peripheral_arteries` and `soft_tissues_of_the_neck`. RadiusOS's migration drops a
field a release removes from every user's copy, so get sign-off per CONTRIBUTING ground rule 2 and name
the reviewer in the PR.

### 5. Release — only after the frontend that accepts `role` is released

Follow [CONTRIBUTING → Releasing a component](../CONTRIBUTING.md#releasing-a-component):

1. Promote `dev` to `main`.
2. Tag `field-library-v17` (message `Field library v17`) on the content commit.
3. `manifests/field_library_manifest.json`: **add** a v17 entry whose `minRadiusOS` is that frontend
   release, and cap the v10 entry's `maxRadiusOS` just below it, so the ranges do not overlap. An older
   RadiusOS would accept v17 but ignore its roles and still stamp the user's copy `version` 17; after
   upgrading, migration would see nothing newer and never fill the roles in. So it keeps receiving v10.
4. Move the CHANGELOG entries to a `[field-library-v17]` section and add its link.
5. Bring `dev` level with `main`.

## Acceptance criteria

1. The file at the tag is `version` 17, parses, and passes the frontend's validator.
2. Exactly the eight fields above carry `role`; each absorbed field matches its container.
3. The manifest serves v17 only to RadiusOS releases that accept `role`, and v10 to older ones.
4. RadiusOS's shipped `field_library.json` is byte-identical to the v17 file.

## Release order

1. Backend: checker prompt & upload discard deployed.
2. Frontend: released with `role` support and the identical v17 file.
3. This guide's step 5.
4. Backend: stored-row cleanup run.
