# CLAUDE.md

## Repository Intent

This repository coordinates shared UBE conversion work using text files and diffs.

Keep in Git:
- Docs
- CSV manifests
- Patch source definitions
- Papyrus source
- Configs
- MCP and skill files

Keep out of Git:
- Converted mesh binaries
- Texture binaries
- Built plugins
- Other large game assets

Those belong in the shared cloud drive.

## Collaboration Rules

1. Before starting work, inspect the relevant manifest row and claim it if needed.
2. When making a change related to a mesh, armor, or race, update the corresponding manifest in the same PR.
3. Use existing status vocabulary from `docs/manifest-statuses.md`.
4. Keep one row per armor or item in `manifests/armor_manifest.csv`.
5. Assume shared-drive paths refer to the final mod-relative asset destination.
6. Do not add Armory Data Manipulator as a requirement.

## What To Check

### Armor items

Confirm and track:
- Vanilla-body textures converted for UBE when required
- Weight slider support tested and working
- Dynamic Lowered Hoods patching handled when relevant
- xEdit armor addon patching completed
- Patch plugin status recorded
- ADM dependency remains clear

### Race items

Confirm and track:
- Race patched to behave like the intended vanilla Requiem race baseline
- Vanilla race support removed only after replacement conversion is complete
- Per-race conversion status captured in `manifests/race_manifest.csv`

## Preferred Behavior

- Make minimal, reviewable edits.
- Preserve CSV formatting and headings.
- Add notes when a row is blocked, ambiguous, or waiting on external assets in the shared drive.
