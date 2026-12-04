---
title: "gdmp.net"
description: "Messages between the server script and client scripts."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
Messages between the server script and the client scripts. A channel is 1..23 characters of `A-Z a-z 0-9 _ . : -`; names
starting with `gdmp.` are GDMP's own. Data is any JSON value, at most 1600 bytes as JSON.

| Call | What it does |
|---|---|
| client: `send(channel, data)` → bool | to the server script |
| server: `send(playerId, channel, data)` → bool | to one player's client script |
| server: `broadcast(channel, data)` → bool | to every player |
| `onMessage(cb)` | `cb({from, channel, data})`; `from` = the player id (0 = the server) |

Rates: server → clients ≤ 120 messages / s; each client → server ≤ 30 / s.
