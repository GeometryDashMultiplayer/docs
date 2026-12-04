---
title: "gdmp.time"
description: "Timers and the clock."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
| Call | What it does |
|---|---|
| `now()` | milliseconds on this host's clock (monotonic) |
| `after(ms, fn)` → id | run `fn` once, `ms` from now |
| `every(ms, fn)` → id | run `fn` every `ms` |
| `cancel(id)` → bool | stop a timer |
| `onTick(fn)` | `fn(nowMs)` on every engine tick (the server: ~30 / s; a client: every game frame batch) |
