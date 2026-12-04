---
title: "gdmp.state"
description: "Shared key -> value state the server writes and every client reads."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
Shared key → value state: the server writes, every client reads and hears changes. A late joiner gets everything.

| Call | What it does |
|---|---|
| `get(key)` / `keys()` | both sides |
| server: `set(key, value)` / `delete(key)` | value = any JSON value |
| client: `onChanged(cb)` | `cb({key, value, deleted})` |



## TypeScript

The declarations from [the GDMP types](/scripting/typescript/) (`namespace GDMP`), comments included:

```ts
interface StateServer extends StateCommon {
  set(key: string, value: Json): void;
  delete(key: string): void;
}

interface StateClient extends StateCommon {
  onChanged(cb: Callback<[change: StateChange]>): void;
}

interface StateChange { readonly key: string; readonly value: Received; readonly deleted: boolean }
```
