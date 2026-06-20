# ADR-008: All external references are pinned to exact versions

**Status:** Accepted  
**Date:** 2026-06

## Context

The architecture loads external resources at runtime — Kaplay from a CDN, preset files, world definitions, scenario definitions. If any of these change silently, existing save records may fail to reconstruct the game state they were saved in. A player's ten-hour save should not break because a library released a patch.

## Decision

All external references are pinned to exact versions:

**Libraries** — CDN URLs include the exact version number:
```json
"libraries": {
  "kaplay": "https://cdn.jsdelivr.net/npm/kaplay@3001.0.1/dist/kaplay.js"
}
```

Not `kaplay@3001` (major only) or `kaplay@latest`. The exact patch version is specified.

**World and scenario references in save records** — when the architecture moves to separate repos, these will be raw GitHub URLs pinned to commit SHAs:
```
https://raw.githubusercontent.com/user/repo/a3f9c2d8/world/zelda-top-down/world.json
```

For the same-repo PoC, relative paths are used and versioning is implicit in the repo's commit history. The move to pinned SHA URLs is a single explicit step (ADR-009).

**Preset registry** — the loader's config block references a specific version of the registry. Updating the registry version in the loader is a deliberate action.

## Alternatives considered

**Floating versions** (`@latest`, `@3`) — convenient for development but hazardous for a save-dependent system. A library update breaking a world format would silently corrupt all existing saves.

**Local copies of all libraries** — maximum stability but defeats the purpose of CDN loading and requires manual update management.

**Content hashing** — verify fetched content against a declared hash. Stronger than version pinning but adds complexity and breaks whenever a CDN legitimately reserializes JSON. Version pinning is sufficient for the threat model (accidental breakage, not adversarial).

## Consequences

- Updating Kaplay is a deliberate, one-line change in world.json — not something that happens automatically
- A save record from two years ago will load correctly as long as the pinned URLs remain resolvable (jsdelivr and raw GitHub both maintain permanent historical URLs)
- When moving to separate repos (ADR-009), commit SHA pinning in save records makes them immutable references — the content cannot change under them
- Development iteration uses floating versions locally; pinning is enforced before committing a world or scenario intended for use with real save records
