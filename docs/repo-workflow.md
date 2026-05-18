# Repo Workflow

## What This Repo Is For

Use this repo to coordinate work, review changes, and store all text-based project assets.

Use the shared drive for:
- Converted meshes
- Converted textures
- Built plugin binaries
- Other non-diffable assets

## Standard Contributor Workflow

1. Pull the latest repo changes.
2. Find the work item in the relevant manifest.
3. Claim the row by filling `claimed_by` and updating the status.
4. Do the actual binary asset work in your local modding setup.
5. Put finished binary output into the shared drive path listed in the manifest.
6. Update the manifest row with current status, date, QA state, and notes.
7. Open a pull request with the manifest update and any related docs, configs, or source definitions.

## Which Manifest To Use

### `manifests/mesh_manifest.csv`

Use this for per-mesh conversion tracking.

### `manifests/armor_manifest.csv`

Use this for one row per armor or item that needs release-readiness tracking.

### `manifests/race_manifest.csv`

Use this for race-level compatibility and conversion tracking.

## Row Ownership

- Claim work before starting if the row is unclaimed.
- If someone else has already claimed a row, coordinate before changing ownership.
- Use `notes` for blockers, assumptions, or external dependencies.

## Pull Request Expectations

- Keep PRs scoped and readable.
- Update the matching manifest in the same PR as the work description.
- If a binary asset was produced, mention its shared-drive location in the PR notes if useful.
- Do not commit generated mesh, texture, or plugin binaries to Git.

## Suggested Branch Naming

- `docs/...` for documentation-only changes
- `manifest/...` for tracking updates
- `patch/...` for xEdit or source-definition work
- `script/...` for Papyrus work

## Sorting Convention

To keep diffs readable:
- `mesh_manifest.csv`: sort by `drive_output_path`
- `armor_manifest.csv`: sort by `source_mod`, then `display_name`
- `race_manifest.csv`: sort by `race_id`
