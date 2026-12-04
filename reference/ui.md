---
title: "gdmp.ui"
description: "Native UI over the game, in GD's own fonts: labels, buttons, icons, sprites."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** client.


GDMP-owned native UI drawn over the game, in GD's own fonts.

| Call | What it does |
|---|---|
| `createWindow({title, x, y, width, height, visible, transparent})` → window | UI points (`screen()`), top-left origin |
| window `.addLabel({text, x, y, width, height, font, align, size, color})` → element | text ≤ 48 characters |
| window `.addButton({...same})` → element | |
| window / element `.setText(text)` | |
| element `.onClick(cb)` | buttons |
| `destroy(obj)` `get(obj)` → snapshot `setVisible(obj, visible)` | |
| `screen()` → `{width, height}` \| null | the surface in UI points (null before the first level) |
| `setCursor(visible)` → the previous request | (level 93) the MOUSE CURSOR: GD hides it during play; `true` keeps it shown (a panel or a menu to click), `false` gives GD its own behaviour back. It ends with the experience |

Styles: `font` 1..60 (GD's fonts; 0 = GDMP's stroke font), `align` `"left" | "center" | "right"`, `size` 0.25..4,
`color` `"#RRGGBB"` or a number, `opacity` 0..1 (level 90).

Level 90 adds pictures and fades:

| Call | What it does |
|---|---|
| window `.addIcon({x, y, width, height, player})` → element | that player's REAL GD icon (their cube, icon id and colours), centred in the box and scaled to fit |
| window `.addIcon({x, y, width, height, icon, primary, secondary})` → element | an explicit look: GD cube icon 1..999, two colours |
| window `.addSprite({x, y, width, height, frame, size, color, opacity})` → element | one of GD's own loaded sprite frames (`"GJ_completesIcon_001.png"` is GD's check mark), fitted to the box x `size`; `color` tints it |
| element `.setStyle({color, opacity, size})` → bool | only what is given changes (a fade: call it from `gdmp.time.every`) |
| window / element `.setPosition(x, y)` → bool | (level 91) the new top-left in UI points (a window's on the surface, an element's in its window), -4096..4096. What is drawn **moves** -- nothing is rebuilt -- so it can run every frame (a minimap, a marker that follows something). A bad value throws `TypeError` |

```js
// a kill-feed line that fades out over half a second, 3 s after it appeared
const line = feed.addLabel({ x: 0, y: 0, text: "Ann is IT!", font: 1, size: 0.7, color: "#ff5555" });
gdmp.time.after(3000, () => {
  let o = 1;
  const t = gdmp.time.every(50, () => { o -= 0.1; line.setStyle({ opacity: Math.max(0, o) }); if (o <= 0) { gdmp.time.cancel(t); gdmp.ui.destroy(line); } });
});
```
