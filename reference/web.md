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
| view `.onLoad(cb)` | `cb({type: "load", browser, ok, status, url})`, or when it failed `{type, browser, ok: false, code, error}` |
| view `.onMessage(cb)` | `cb({type: "message", browser, text})`: what the page sent with `window.gdmp.postMessage(text)` |
| view `.onClose(cb)` | `cb({type: "close", browser, ok, reason})` |
| `destroy(view)` `get(view)` → snapshot `setVisible(view, v)` `setPosition(view, x, y)` | |

Good to know (measured with the Meadow package): a game has **4 pages at most**, and GDMP's own start-up page may hold
one of them for a moment; a destroyed page frees its slot a moment later, so a `create` right after a `destroy` can return
`null` -- try again on the next tick. The mouse goes to the topmost VISIBLE page under the cursor, even where that page is
transparent: hide (`setVisible(view, false)`) the pages that overlap a page people should click. A page repaints (and is
uploaded to the game) whenever something on it moves, so keep endless CSS animations off pages that stay on screen.



## TypeScript

The declarations from [the GDMP types](/scripting/typescript/) (`namespace GDMP`), comments included:

```ts
/** `ok`: `status` and `url` are set; not ok: `code` and `error`. */
interface WebLoadEvent { readonly type: 'load'; readonly browser: WebView; readonly ok: boolean;
                         readonly status?: number; readonly url?: string; readonly code?: number; readonly error?: string }

/** `text`: what the page sent with `window.gdmp.postMessage(text)`. */
interface WebMessageEvent { readonly type: 'message'; readonly browser: WebView; readonly text: string }

interface WebCloseEvent { readonly type: 'close'; readonly browser: WebView; readonly ok: boolean; readonly reason: string }

interface WebView {
  /** To the page (`window.gdmp.onMessage`). */
  postMessage(text: string): boolean;
  onLoad(cb: Callback<[event: WebLoadEvent]>): void;
  onMessage(cb: Callback<[event: WebMessageEvent]>): void;
  onClose(cb: Callback<[event: WebCloseEvent]>): void;
}

interface Web {
  /** `url` inside the package (`gdmp://pkg/...`). At most 4 pages; may return null right after a destroy. */
  create(options: { url: string; x?: number; y?: number; width?: number; height?: number; visible?: boolean; transparent?: boolean }): WebView | null;
  destroy(view: WebView): void;
  get(view: WebView): { readonly [key: string]: unknown } | null;
  setVisible(view: WebView, visible: boolean): void;
  setPosition(view: WebView, x: number, y: number): void;
}
```
