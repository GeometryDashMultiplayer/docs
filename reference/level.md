---
title: "gdmp.level"
description: "The running Geometry Dash level, and GD's spawn groups."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** client.


The Geometry Dash level that is running, as a document (read-only in Play).

| Call | What it does |
|---|---|
| `getTitle()` `getObjectCount()` `getRevision()` `isEditable()` | |
| `getObject(index)` → object \| null, `list(start?, count?)` → object[] | ≤ 2000 per call, document order |
| `onChanged(cb)` | `cb(change)` on every level transition / edit |
| Build: `getByHandle(handle)` `create(desc)` `update(handle, patch)` `remove(handle)` `transaction(fn)` | edit the working copy (Save to Package writes it) |
| `spawn(group)` (client) / `spawn(group[, playerId])` (server) → bool | fire GD's own spawn group 1..9999 in the players' level |



## TypeScript

The declarations from [the GDMP types](/scripting/typescript/) (`namespace GDMP`), comments included:

```ts
/** A GD level object, as a frozen value. Groups GD did not store are absent. */
interface LevelObject {
  /** Its index in the level (document order). */
  readonly id: number;
  /** Build: the working copy's stable handle (what create / update / remove take). */
  readonly handle?: number;
  /** GD's object id (1 = the default block). */
  readonly objectId: number;
  readonly type: string;
  readonly category: string;
  readonly trigger: boolean;
  readonly revision: number;
  readonly position?: Vec2;
  readonly rotation?: number;
  readonly scale?: { readonly x?: number; readonly y?: number; readonly legacy?: boolean };
  readonly flip?: { readonly x?: boolean; readonly y?: boolean };
  readonly warp?: { readonly x?: number; readonly y?: number };
  readonly editor?: { readonly layer1?: number; readonly layer2?: number; readonly zLayer?: number; readonly zOrder?: number; readonly order?: number };
  readonly flags?: { readonly highDetail?: boolean; readonly dontFade?: boolean; readonly dontEnter?: boolean; readonly noGlow?: boolean; readonly noTouch?: boolean };
  readonly groups?: readonly number[];
  readonly parentGroups?: readonly number[];
  readonly groupParent?: boolean;
  readonly areaParent?: boolean;
  readonly linkedGroup?: number;
  readonly color?: { readonly main?: number; readonly secondary?: number; readonly legacy?: number; readonly mainHsv?: Hsv;
                     readonly mainHsvEnabled?: boolean; readonly secondaryHsv?: Hsv; readonly secondaryHsvEnabled?: boolean };
  /** The trigger's / object's own properties GDMP maps, by name. */
  readonly properties?: { readonly [name: string]: unknown };
  /** How well GDMP knows this object. */
  readonly support: { readonly known: boolean; readonly mapped: boolean; readonly visual: string; readonly semantics: string;
                      readonly unexposedProperties: number };
}

interface LevelChange {
  readonly reason: 'loaded' | 'unloaded' | 'unavailable' | 'coalesced' | 'objectCreated' | 'objectUpdated' | 'objectRemoved' | 'transaction';
  readonly revision: number;
  readonly title: string;
  readonly objectCount: number;
  /** Build: the object a working-copy change concerned (identity only). */
  readonly object: { readonly handle: number; readonly id: number; readonly objectId: number } | null;
  readonly levelId?: number;
  readonly platformer?: boolean;
  /** Why, for `"unavailable"`. */ readonly detail?: string;
  /** For `"coalesced"`. */ readonly dropped?: number;
  /** For `"transaction"`. */ readonly steps?: number;
}

interface LevelRead {
  getTitle(): string;
  getObjectCount(): number;
  getRevision(): number;
  isEditable(): boolean;
  getObject(index: number): LevelObject | null;
  /** At most 2000 per call, document order. */
  list(start?: number, count?: number): LevelObject[];
  onChanged(cb: Callback<[change: LevelChange]>): void;
}

interface LevelClient extends LevelRead {
  /** Fire GD's own spawn group 1..9999 in this player's level. */
  spawn(group: number): boolean;
}

interface LevelServer {
  /** Fire GD's own spawn group 1..9999 in the players' level, for everyone or one player. */
  spawn(group: number, playerId?: PlayerId): boolean;
}

interface LevelDesc {
  /** GD's object id (create: required). */ objectId?: number;
  position?: { x: number; y: number };
  rotation?: number;
  /** One number, or each axis. */ scale?: number | { x?: number; y?: number };
  flip?: { x?: boolean; y?: boolean };
  groups?: number[];
  editor?: { layer1?: number; layer2?: number; zLayer?: number; zOrder?: number };
  /** GD colour channel ids. */ color?: { main?: number; secondary?: number };
  properties?: { [name: string]: unknown };
}

interface LevelWrite extends LevelRead {
  getByHandle(handle: number): LevelObject | null;
  create(object: LevelDesc & { objectId: number }): LevelObject | null;
  update(handle: number, patch: LevelDesc): LevelObject | null;
  remove(handle: number): boolean;
  /** Several edits as one undo step. `false`: nothing was applied. */
  transaction(fn: () => void): boolean;
}
```
