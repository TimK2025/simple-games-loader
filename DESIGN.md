# Game Loader — Design Document

## Project overview

A static HTML file served via GitHub Pages that lets a user load a game world and scenario defined as JSON files, authenticate via Bluesky (atproto), and save/load game state to their own PDS (Personal Data Server). No server backend. No build step.

The core novelty is fully decentralized, user-owned save state via atproto, combined with a data-driven architecture where worlds, scenarios, and presets are portable JSON files that can be hosted anywhere.

---

## Philosophy

**Defaults cascade down. Everything is overridable.**

Every layer of the system declares only what it changes from the layer above. The full configuration at runtime is a deep merge from preset → world → scenario → runtime state. This means:

- A preset captures the conventions of a genre
- A world tunes those conventions for its setting
- A scenario tunes them further for a specific screen or moment
- Runtime events (picking up an item, entering water) can change them live

**Minimum complexity first, single steps up.**

The architecture is designed so each capability — versioned URLs, separate repos, sprite assets, multiplayer (never), new presets — can be added in one well-defined step without restructuring what already exists.

**Includes first.**

Any file that references external resources (libraries, presets, other files) declares those references at the top. Nothing that must be resolved before the file can be interpreted appears after content.

**Objects, not categories.**

There is no fundamental distinction between tiles, entities, enemies, NPCs, or the player. All are objects. Differences in behavior emerge from declared properties and type inheritance, not from which bucket they are placed in.

---

## Dependency chain

```
loader.html
  └─ preset-registry.json          (versioned URL, config block default)
       └─ presets/
            └─ top-down-adventure.json
  └─ save record (atproto)
       └─ scenario (URL + version)
            └─ world (URL + version)
                 ├─ libraries (pinned CDN URLs)
                 ├─ preset reference + overrides
                 ├─ type definitions (with inheritance)
                 ├─ layer definitions
                 ├─ object legend
                 └─ saveEvents / loadBehavior defaults
```

The loader resolves this chain top-to-bottom on every page load. Each step is a fetch; failures surface early with clear error messages.

---

## File structure (same-repo PoC)

```
loader.html
client-metadata.json             ← atproto OAuth metadata
preset-registry.json
presets/
  top-down-adventure.json
world/
  zelda-top-down/
    world.json
scenario/
  zelda-top-down/
    overworld-start/
      scenario.json
DESIGN.md
ADR/
```

When worlds and scenarios move to separate repos, the URLs in the chain become raw GitHub URLs pinned to commit SHAs. The loader does not change.

---

## Key concepts

### Presets

A preset is a curated bundle of defaults for a genre. It captures the physics, input mappings, camera behavior, and rendering conventions that travel together and would feel wrong if separated (e.g. a platformer without horizontal momentum, a top-down game with gravity).

Presets ship with the loader as a default registry. The registry URL is a config block default in loader.html and can be overridden.

Current presets planned: `top-down-adventure`, `platformer`. Others added as needed.

### Worlds

A world declares which libraries to load, which preset to extend, and the object vocabulary (types, layers, legend) that all its scenarios share. A world is the unit of engine compatibility — scenarios are only portable within a world, not across worlds.

### Scenarios

A scenario declares a map (as an ASCII grid using the world's object legend), entity placement, events, and any overrides to world or preset defaults. A scenario does not re-declare types or layers unless it is overriding them.

### Objects

All game elements are objects. An object declaration specifies:
- `type` — inherits from a type definition
- `layer` — named layer (maps to z-index via the layer block)
- `solid`, `interact`, `hostile` etc. — behavior flags; absent means false
- `color` — render fallback when no sprite is declared
- `sprite` — optional; overrides color when present

### Type inheritance

Types are declared in the world and form a simple class hierarchy:

```
tile      → static, z: ground
entity    → z: object
  enemy   → extends entity, hostile: true, solid: true
  npc     → extends entity, interact: true, solid: true
  player  → extends entity, movement: inherited
```

A scenario or runtime event can override any property of any type for its scope.

### Layer system

Named layers are defined in the world as a mapping to z-index numbers. Objects reference layers by name. Numeric z-index is available as a direct override when something needs to sit between named layers.

```json
"layers": {
  "ground": 0,
  "object": 1,
  "sky": 2,
  "ui": 99
}
```

### Save and load

Save behavior is declared policy, not hardcoded logic. The default is no saves (`saveEvents: []`). Worlds opt into save triggers; scenarios can override them.

Load is the reverse of save by default. Asymmetric load behavior is declared explicitly via `loadBehavior`, field by field.

Save records live in the user's atproto PDS under the collection `app.wordgridgame.save` (TBD — collection name to be finalized). Each record references the scenario URL and world URL that produced it, enabling the loader to reconstruct the full dependency chain from a save record alone.

### atproto integration

Authentication is via Bluesky OAuth using `@atproto/oauth-client-browser` loaded via esm.sh. No server backend is required. The OAuth client uses a `client-metadata.json` file served from the same GitHub Pages origin.

Save records are stored with lexicon-scoped permissions (`repo:app.*.save?action=create` etc.) — not broad `transition:generic` access.

---

## Runtime override cascade

At any point during a scenario, events can push overrides onto a runtime stack:

```
preset defaults
  + world overrides
    + scenario overrides
      + runtime overrides (current)
```

Whether runtime overrides persist to the save record is controlled by the scenario's `saveEvents` and `loadBehavior` declarations. The default is that runtime overrides are not saved.

Examples of legitimate runtime overrides:
- Entering water: `moveSpeed: 60` (from world default of 150)
- Low-gravity zone: `gravity: 20`
- Time-shift sequence: `timeScale: 0.3`

---

## What is deliberately out of scope

- Multiplayer of any kind
- Server-side logic
- A build step
- Proprietary asset formats (sprite sheets are supported; proprietary packing formats are not)
- A map editor (scenarios are hand-authored JSON for the PoC; a visual editor is a future separate project)

---

## ADR index

| ADR | Decision |
|-----|----------|
| [ADR-001](ADR/001-dependency-chain.md) | Loader resolves a chain: preset-registry → preset → world → scenario |
| [ADR-002](ADR/002-cascading-overrides.md) | Defaults cascade down; everything is overridable at every level |
| [ADR-003](ADR/003-unified-object-model.md) | No tile/entity distinction; all game elements are objects |
| [ADR-004](ADR/004-type-inheritance.md) | Object types form a class hierarchy declared in the world |
| [ADR-005](ADR/005-named-layers.md) | Named layers map to z-index via a definition block |
| [ADR-006](ADR/006-save-load-policy.md) | Save behavior is declared policy; load is symmetric by default |
| [ADR-007](ADR/007-preset-system.md) | Genre presets are curated default bundles in a separate versioned registry |
| [ADR-008](ADR/008-pinned-versions.md) | All external references are pinned to exact versions |
| [ADR-009](ADR/009-same-repo-start.md) | PoC uses same repo; separate repos added in one explicit step later |
| [ADR-010](ADR/010-atproto-saves.md) | Save state stored in user's atproto PDS with lexicon-scoped permissions |
