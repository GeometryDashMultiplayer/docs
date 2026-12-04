---
title: "gdmp.player"
description: "The local player: respawn, teleport, freeze, free movement."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** Play client.


The local player.

| Call | What it does |
|---|---|
| `respawn()` `teleport(x, y)` / `teleport({x, y})` `freeze(on = true)` `isFrozen()` | |
| `setMovement(mode, {speed})` → bool | (level 92) **free (X/Y) movement**: `"free"` = the player walks in all four directions like a top-down game -- W / S / arrows up and down (GDMP: no gravity, no jumping), A / D / arrows left and right (GD's own walk, its top speed set to match); GD's collisions, hazards and camera stay. `speed` = the walking speed in every direction in blocks per second, 0.5..40 (default: GD's walking speed, 10.39); diagonals are evened out (no faster than straight). The icon stays upright (a small waddle while walking). `"walk"` (level 103) = **left / right only**: GD's walk at `speed`, no jumping, no gravity, the height held, up / down do nothing -- a ground-level game (a rider, a side-scroller town). `"platformer"` = GD's movement (gravity back). Kept across respawns and levels until changed; ends with the experience. A bad value throws `TypeError` |
| `getMovement()` | `{mode: "free" \| "walk" \| "platformer", speed}` (speed in blocks per second; 0 for platformer) |
| `onControl(cb)` | `cb({op, x?, y?, on?, mode?, speed?, queued, from: "server"})` — what the server did to this player (`op` `"movement"`: level 92) |

No script at all: a Studio text object **`gdmp move free`** in the level does the same for every player (see [Free movement](/studio/movement/); `w=` `h=` make it an area).



## TypeScript

The declarations from [the GDMP types](/scripting/typescript/) (`namespace GDMP`), comments included:

```ts
type MovementMode = 'free' | 'walk' | 'platformer';

interface ControlEvent {
  readonly op: 'respawn' | 'teleport' | 'freeze' | 'movement' | string;
  readonly x?: number; readonly y?: number; readonly on?: boolean;
  readonly mode?: MovementMode; readonly speed?: number;
  readonly queued: boolean;
  readonly from: 'server';
}

interface LocalPlayer {
  respawn(): boolean;
  teleport(x: number, y: number): boolean;
  teleport(position: { x: number; y: number }): boolean;
  freeze(on?: boolean): boolean;
  isFrozen(): boolean;
  /** Level 92 (`"walk"`: level 103). `speed` in blocks per second, 0.5..40. */
  setMovement(mode: MovementMode, options?: { speed?: number }): boolean;
  getMovement(): { readonly mode: MovementMode; readonly speed: number };
  onControl(cb: Callback<[event: ControlEvent]>): void;
}
```
