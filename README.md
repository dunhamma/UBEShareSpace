# UBEShareSpace

This repository is the text-only coordination and source workspace for the UBE sharing project.

It is intended to hold:
- Documentation
- Workflow instructions
- Mesh, armor, and race manifests
- xEdit patch source definitions
- Papyrus scripts (`.psc`)
- Config files
- MCP server and skills content

It is not intended to hold:
- Converted mesh binaries
- Texture binaries
- Built plugin binaries (`.esp`, `.esm`, `.esl`)
- Other large or hard-to-diff assets

Those assets should live in the shared cloud drive, using the same folder layout the final mod expects.

## Repo Layout

```text
UBEShareSpace/
  .github/
    PULL_REQUEST_TEMPLATE.md
  docs/
    manifest-statuses.md
    patching-requirements.md
    repo-workflow.md
    shared-drive-layout.md
  manifests/
    armor_manifest.csv
    mesh_manifest.csv
    race_manifest.csv
  mcp/
  skills/
  kb/
  patches/
    source-definitions/
    xedit/
  papyrus/
  configs/
  tools/
  AGENTS.md
  CLAUDE.md
  README.md
```

## Core Rules

1. Keep Git for text and coordination only.
2. Put converted mesh and texture outputs in the shared drive, not in this repo.
3. Track work in manifests so multiple contributors can claim, review, and finish tasks without collisions.
4. Use pull requests to update manifests, docs, scripts, configs, and patch definitions.
5. Do not rely on Armory Data Manipulator for this project.

## Quick Start For Humans

1. Read [docs/repo-workflow.md](docs/repo-workflow.md).
2. Check [manifests/armor_manifest.csv](manifests/armor_manifest.csv), [manifests/mesh_manifest.csv](manifests/mesh_manifest.csv), or [manifests/race_manifest.csv](manifests/race_manifest.csv).
3. Claim a row before starting work.
4. Put produced binaries into the shared drive.
5. Open a PR that updates the manifest and any related text files.

## Quick Start For Models

- Codex should read [AGENTS.md](AGENTS.md).
- Claude should read [CLAUDE.md](CLAUDE.md).
- Both should preserve the text-only rule and update manifests as part of every relevant change.
