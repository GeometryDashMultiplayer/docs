---
title: "gdmp.web"
description: "Web pages from your package, drawn in the game."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** client.


Web pages from the package's `ui/` folder, drawn in the game.

| Call | What it does |
|---|---|
| `create({url, x, y, width, height, visible = true, transparent = false})` → view | `url` inside the package (`gdmp://pkg/...`) |
| view `.postMessage(text)` | to the page (`window.gdmp.onMessage`) |
| view `.onLoad(cb)` `.onMessage(cb)` `.onClose(cb)` | from the page: `window.gdmp.postMessage(text)` |
| `destroy(view)` `get(view)` → snapshot `setVisible(view, v)` `setPosition(view, x, y)` | |

Good to know (measured with the Meadow package): a game has **4 pages at most**, and GDMP's own start-up page may hold
one of them for a moment; a destroyed page frees its slot a moment later, so a `create` right after a `destroy` can return
`null` -- try again on the next tick. The mouse goes to the topmost VISIBLE page under the cursor, even where that page is
transparent: hide (`setVisible(view, false)`) the pages that overlap a page people should click. A page repaints (and is
uploaded to the game) whenever something on it moves, so keep endless CSS animations off pages that stay on screen.
