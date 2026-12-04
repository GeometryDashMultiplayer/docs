---
title: "gdmp.zones"
description: "Rectangles and circles players enter and leave."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
Rectangles (or circles) players enter and leave; evaluated on every tick from the players' positions.

| Call | What it does |
|---|---|
| `add({id, x, y, width, height})` / `add({id, x, y, radius})` | `x, y` = the bottom-left corner (rectangle) or the centre (circle) |
| `remove(id)` / `list()` | |
| `onEnter(cb)` / `onLeave(cb)` | `cb({zone, playerId})`. A Studio zone has the id `studio:<name>` |
