---
title: "gdmp.data"
description: "Persistent data stores and leaderboards."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** server. **Since API level 93.**


**Persistent data**: a player's save, a shared world, a leaderboard -- kept between sessions and server restarts.
Server scripts only, capability `data`. The full guide, the limits and where the data lives: [Saving data](/scripting/data/).

| Call | What it does |
|---|---|
| `getStore(name)` → store | JSON values. `name`: 1..64 of `A-Z a-z 0-9 _ - .` |
| store `.get(key)` / `.getEntry(key)` | → the value / `{value, version, updated, users}`, or `null` |
| store `.set(key, value[, {ifVersion, users}])` | → `{version, updated}`; `ifVersion` = only if the key is at that version (0 = new keys only) |
| store `.update(key, fn[, {users}])` | → the new value: `fn(old, meta)` returns it (`undefined` = no change); re-run on a conflict |
| store `.increment(key[, step])` / `.remove(key[, {ifVersion}])` / `.list({prefix, cursor, limit})` | → the number / existed / `{keys, cursor}` |
| `getOrderedStore(name)` → ordered store | numbers: `get` `set` `increment` `remove`, `.top(limit[, {ascending, cursor}])` → `{entries: [{key, value, rank}], cursor}`, `.rank(key)` |
| `status()` | → `{backend: "local" \| "hub", environment: "local" \| "dev" \| "live", ...}` |

Every method returns a Promise; a refusal rejects with `error.code` (`RATE_LIMITED` + `retryAfterMs`, `CONFLICT`,
`TOO_LARGE`, `QUOTA`, `NOT_A_NUMBER`, `UNAVAILABLE`, ...). Keys: 1..128 printable ASCII. Values: <= 256 KB as JSON.
Budgets per minute: reads / writes 60 + 10 × players, lists 10 + 2 × players, one write per key per second.

```js
const saves = gdmp.data.getStore("players");
gdmp.players.onSpawn(async p => {
  const save = (await saves.get("name:" + p.name)) || { gold: 500 };
  gdmp.log(p.name, "has", save.gold, "gold");
});
```
