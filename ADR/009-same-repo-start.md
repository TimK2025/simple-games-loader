# ADR-009: PoC uses same repo; separate repos added in one explicit step later

**Status:** Accepted  
**Date:** 2026-06

## Context

The long-term architecture has worlds and scenarios in separate repositories, referenced by pinned URLs, so that anyone can host a world or scenario independently. However, implementing this from the start adds complexity (cross-repo URL management, CORS headers, SHA pinning workflow) before the core architecture is proven.

## Decision

The PoC uses a single GitHub Pages repo for everything:

```
loader.html
preset-registry.json
presets/
world/
scenario/
```

World and scenario references within the PoC use relative paths. The loader is written to accept full URLs wherever it expects a path, so relative paths are a degenerate case of the full architecture, not a workaround.

The move to separate repos is a single well-defined step:
1. Move world and scenario files to their own repos
2. Replace relative paths in save records and cross-references with raw GitHub URLs pinned to commit SHAs
3. Confirm CORS headers are set correctly (GitHub Pages sets `Access-Control-Allow-Origin: *` by default)
4. Loader.html does not change

## Alternatives considered

**Separate repos from day one** — proves the full architecture immediately but adds URL management complexity before the game loop, save system, and object model are verified.

**Monorepo forever** — simplest operationally but defeats the "anyone can host a world" goal and makes versioned world/scenario references awkward.

## Consequences

- The PoC is simpler to set up and iterate on
- Every architectural seam is still present and exercised — the loader still fetches world.json and scenario.json; they just happen to be on the same origin
- The migration to separate repos is low-risk because the loader already treats paths as URLs
- Same-repo worlds and scenarios remain a valid deployment option after the migration — "ships with" content is a legitimate pattern
