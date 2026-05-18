# Shared Drive Layout

The shared cloud drive should mirror the layout expected by the final mod wherever possible.

## Recommended Top Level

```text
UBE-Shared/
  meshes/
  textures/
  _wip/
    contributor-name/
  _qa/
  _references/
```

## Folder Guidance

### `meshes/`

Store final converted mesh outputs here using their final mod-relative path.

### `textures/`

Store final converted textures here using their final mod-relative path.

### `_wip/`

Optional staging area for temporary work that is not ready for final placement.

### `_qa/`

Optional area for screenshots, notes, or comparison material used during review.

### `_references/`

Optional holding area for non-repo reference material that the team needs access to.

## Important Rule

If a path is recorded in a repo manifest, it should describe the asset's final shared-drive destination, not a contributor's private scratch location.
