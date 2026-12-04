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
