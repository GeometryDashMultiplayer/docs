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
