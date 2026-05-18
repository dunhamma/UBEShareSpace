# AGENTS.md

## Purpose

This repository is the text-only coordination layer for a shared UBE conversion workflow.

Use the repo for:
- Manifests
- Documentation
- Patch source definitions
- Papyrus source scripts
- Configs
- MCP and skills content

Do not put binary mod assets in this repo. Converted meshes, textures, and built plugins belong in the shared cloud drive.

## Working Rules

1. Read `README.md` and `docs/repo-workflow.md` before making structural changes.
2. Treat the manifests in `manifests/` as the source of truth for work status.
3. If you touch an armor, mesh, or race workflow item, update the corresponding manifest in the same change.
4. Prefer small, reviewable PRs that do one thing clearly.
5. Preserve CSV headers and row ordering conventions.
6. Never introduce Armory Data Manipulator as a dependency for this project.
7. If output paths are mentioned, treat them as shared-drive paths, not repo paths, unless the file clearly belongs in Git.

## Manifest Expectations

### `manifests/mesh_manifest.csv`

Use for per-mesh conversion tracking, ownership, output location, and QA state.

### `manifests/armor_manifest.csv`

Use one row per armor or item. This file tracks whether each item meets project requirements:
- UBE texture conversion done where needed
- Weight slider tested and working
- Dynamic Lowered Hoods patching handled where needed
- xEdit armor addon patching handled
- Patch plugin state tracked
- No Armory Data Manipulator dependency

### `manifests/race_manifest.csv`

Use for race conversion and compatibility work, including:
- Matching target behavior to vanilla Requiem race expectations
- Removing vanilla race support once replacement support is complete
- Confirming each race conversion is done

## Editing Guidance

- Keep documentation practical and explicit.
- Prefer updating existing docs and manifests over creating duplicate tracking files.
- If a requirement is unclear, add a concise note to the relevant row instead of inventing new status values.
- Keep status terms aligned with `docs/manifest-statuses.md`.
