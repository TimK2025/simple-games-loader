# ADR-010: Save state stored in user's atproto PDS with lexicon-scoped permissions

**Status:** Accepted  
**Date:** 2026-06

## Context

Save state needs to persist across sessions without a backend server. Options include localStorage (device-local only, lost on browser clear), a third-party sync service (dependency, account required), or a decentralized identity-linked store. The project already uses atproto for authentication.

## Decision

Save records are stored in the user's atproto PDS (Personal Data Server) — the same infrastructure that hosts their Bluesky data, but under a game-specific collection.

**Collection naming:** `app.GAMENAME.save` (TBD — to be finalized per world or per loader).

**Permissions:** OAuth authorization requests only the specific lexicon-scoped permissions needed:
```
repo:app.GAMENAME.save?action=create
repo:app.GAMENAME.save?action=update
repo:app.GAMENAME.save?action=read
```

This is not broad `transition:generic` access. The user sees exactly what the application is requesting permission to read and write.

**Record shape:**
```json
{
  "$type": "app.GAMENAME.save",
  "scenarioRef": "<url or relative path>",
  "worldRef": "<url or relative path>",
  "savedAt": "<event name that triggered save>",
  "playerState": {
    "position": {},
    "inventory": {},
    "flags": {}
  },
  "runtimeOverrides": {},
  "updatedAt": "<ISO timestamp>"
}
```

`runtimeOverrides` is only populated if the scenario's save policy includes it (ADR-006).

**One record per save slot.** The `rkey` (record key) is the save slot identifier — `slot-1`, `slot-2`, etc. Multiple save slots are multiple records under the same collection. The default is a single slot (`self`), matching the word game pattern.

## Alternatives considered

**localStorage** — zero auth required, simplest implementation. Rejected because saves are device-local; a player cannot continue on a different device or browser. This was the key motivating problem.

**Third-party sync (e.g. a backend API)** — portable saves but requires a server, an account system, and ongoing maintenance. Violates the no-backend-server constraint.

**IPFS / content-addressed storage** — decentralized and immutable. Rejected because it requires a separate identity layer and writing is more complex than reading; atproto already provides both identity and mutable storage.

**GitHub Gist as storage** — interesting option, same GitHub dependency already present. Rejected because it requires a separate OAuth flow (GitHub auth vs Bluesky auth) and the UX of "sign in with GitHub to save your game" is less natural than "sign in with Bluesky."

## Consequences

- Saves are portable across devices and browsers — any device where the user signs in can load their saves
- The user owns their save data in the same sense they own their Bluesky posts — it lives in their PDS, not in application storage
- The application cannot access save records without the user's explicit authorization
- atproto PDS availability is a dependency — if the user's PDS is down, saves cannot be read or written (the game still runs; save events fail silently with a visible error)
- The collection name and record shape are not yet registered as a formal atproto lexicon — this is acceptable for a PoC and becomes a consideration if the architecture is published for others to use
