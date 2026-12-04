---
title: "gdmp"
description: "gdmp.version and gdmp.log."
---

<!-- Made from the GDMP API spec by the GDMP team (website/scripts/sync-docs.mjs). Fixes welcome: the team carries them into the spec. -->
**Runs on:** root.


| Call | What it does |
|---|---|
| `gdmp.version` | `"103"`: the API level (`"77"` = 1.0 as frozen) |
| `gdmp.log(...values)` | one line in the log (`[JS] <package>:<script>: ...`); values are joined with spaces |
