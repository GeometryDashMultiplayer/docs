---
title: "gdmp.world"
description: "The experience's world document."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** client.


The experience's world document (`world/main.gdw`: spawn points, frames, texts...).

| Call | What it does |
|---|---|
| `getTitle()` `getObjectCount()` `getRevision()` | |
| `getObject(id)` → object \| null, `list()` → object[] | `{id, type, position, rotation, scale, color, ...}` |
| `onChanged(cb)` | `cb({kind, object, revision})` |
| Build: `create(desc)` / `update(id, patch)` / `remove(id)` | edit the world; `gdmp.build.save()` writes it to the package |


## gdmp.build (Build client)


| Call | What it does |
|---|---|
| `save()` → `{ok, bytes, revision, worldHash, elapsedUs}` | the world to the package |
| `isDirty()` → bool | |



## TypeScript

The declarations from [the GDMP types](/scripting/typescript/) (`namespace GDMP`), comments included:

```ts
interface WorldObject {
  readonly id: string;
  readonly type: string;
  readonly position: Vec2;
  readonly rotation: number;
  readonly scale: number;
  readonly color: Rgba;
  readonly width?: number;
  readonly height?: number;
  readonly radius?: number;
  readonly text?: string;
  readonly revision: number;
}

interface WorldChange {
  readonly reason: 'loaded' | 'reset' | 'objectCreated' | 'objectUpdated' | 'objectRemoved' | 'coalesced';
  readonly revision: number;
  readonly title: string;
  readonly objectCount: number;
  /** The object an object event concerned (identity only; `getObject(id)` for the rest). */
  readonly object: { readonly id: string; readonly type: string } | null;
  readonly dropped?: number;
}

interface WorldRead {
  getTitle(): string;
  getObjectCount(): number;
  getRevision(): number;
  getObject(id: string): WorldObject | null;
  list(): WorldObject[];
  onChanged(cb: Callback<[change: WorldChange]>): void;
}

interface WorldDesc {
  id?: string; type?: string; position?: { x: number; y: number }; rotation?: number; scale?: number;
  /** Integers 0..255. */ color?: { r: number; g: number; b: number; a: number };
  width?: number; height?: number; radius?: number; text?: string;
}

interface WorldWrite extends WorldRead {
  /** `type` is required. `null`: the world is not available. A bad value throws `TypeError`. */
  create(object: WorldDesc & { type: string }): WorldObject | null;
  /** Only what is given changes. */
  update(id: string, patch: Omit<WorldDesc, 'id' | 'type'>): WorldObject | null;
  remove(id: string): boolean;
}

interface Build {
  /** The world to the package. */
  save(): { readonly ok: boolean; readonly bytes: number; readonly revision: number; readonly worldHash: string; readonly elapsedUs: number };
  isDirty(): boolean;
}
```
