---
title: "gdmp.input"
description: "The local player's buttons and keys."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** Play client.


| Call | What it does |
|---|---|
| `onButton(cb)` | `cb({button, down, player})` — read only: the game still gets every press. `button`: `"jump"` `"left"` `"right"` (GD's own actions), and (level 92) `"up"` (W / Up) `"down"` (S / Down) `"interact"` (E) `"use"` (F) `"slot1"`..`"slot9"` (1..9) -- keys GD has no action for, read while GD's window is in front. W and Up are also GD's jump keys: they report `"jump"` **and** `"up"` |
