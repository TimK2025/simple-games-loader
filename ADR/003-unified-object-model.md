# ADR-003: No tile/entity distinction; all game elements are objects

**Status:** Accepted  
**Date:** 2026-06

## Context

Most game engines distinguish between tiles (static background elements) and entities (interactive or moving elements). This distinction is convenient for rendering optimization but creates a false categorical boundary — a chest, a wall, a door, a floor, and the player are all things in the world that have position, appearance, and behavior.

## Decision

All game elements are objects. An object declares properties; behavior and rendering emerge from which properties are present:

- No `movement` declared → cannot move
- No `solid` declared → not solid (defaults to false)
- No `interact` declared → cannot be interacted with
- No `sprite` declared → rendered using `color`
- No `z` or `layer` declared → defaults to ground layer (z: 0)
- No `color` declared → invisible (valid for trigger zones)

The distinction between a tile and an entity is therefore a matter of which properties are declared, not which category the object belongs to. A "tile" is just an object with `type: tile` which inherits `static: true` and `layer: ground`.

## Alternatives considered

**Separate tile and entity systems** — conventional approach. Tiles are a grid; entities are a list. Efficient but creates arbitrary distinctions: is a chest a tile or an entity? Is a locked door that can be opened a tile or an entity?

**Component system without types** — every property declared explicitly on every object, no inheritance. Maximum flexibility but maximum verbosity; the legend becomes unreadable for large worlds.

## Consequences

- The object legend in world.json is the single source of truth for all game elements
- Type inheritance (ADR-004) handles the common-case verbosity reduction
- Scenarios can introduce object types the world did not define, simply by declaring them in a local `objects` override block
- Rendering and physics engines receive a uniform object list; the engine adapter (world's init function) handles any internal categorization the library requires
- A trigger zone (invisible, non-solid, interact: true) is a first-class object with no special syntax
