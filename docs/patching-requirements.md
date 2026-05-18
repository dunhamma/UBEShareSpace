# Patching Requirements

This document defines the minimum tracked requirements for release-ready armor and race support work in this project.

## Armor Requirements

Each armor or item tracked in `manifests/armor_manifest.csv` should be evaluated against these requirements.

### 1. UBE texture conversion

If the armor uses textures that rely on the vanilla body, those textures must be converted for UBE support.

Track in:
- `ube_textures_done`

### 2. Weight slider support

Every armor must be tested and working with weight sliders.

Track in:
- `weight_slider_tested`

### 3. Dynamic Lowered Hoods handling

If the armor or item needs Dynamic Lowered Hoods patching, that work must be tracked and completed.

Track in:
- `dynamic_lowered_hoods`

### 4. xEdit armor addon patching

Armor addon patching should be handled in xEdit, not as an untracked manual assumption.

Track in:
- `xedit_armor_addon_patch`
- `patch_plugin_status`

### 5. No Armory Data Manipulator

This project should not depend on Armory Data Manipulator.

Track in:
- `adm_dependency`

Expected value for release-ready items:
- `clear`

## Race Requirements

Each race tracked in `manifests/race_manifest.csv` should be evaluated against these requirements.

### 1. Requiem vanilla behavior alignment

Races should be patched to behave like the intended vanilla Requiem race baseline.

Track in:
- `requiem_vanilla_match`

### 2. Per-race conversion completion

Vanilla race support will be removed, so each required race conversion must be completed before that transition is considered done.

Track in:
- `race_conversion_done`
- `vanilla_support_removed`

### 3. Patch state

Use `patch_status` to reflect the current implementation and review state of the race patching work.
