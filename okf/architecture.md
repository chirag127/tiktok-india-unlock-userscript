---
type: Architecture
description: Structure of the single-file TikTok mirror handoff userscript.
tags: [userscript, tiktok, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `tiktok-india-unlock.user.js`. Grants: GM_getValue, GM_setValue, GM_registerMenuCommand. Runs at document-idle, no frames.

- `DEFAULT_MIRRORS`: name, template url, note. Overridden by stored `mirrors`.
- `idOf`: video id from `/video/<digits>` or `item_id=`.
- `userOf`: handle from `@name`.
- `currentLink`: id from URL or canonical link, user from URL.
- `build`: replaces `{id}` and `{user}`.
- `open`: `window.open(url, "_blank", "noopener")`; alerts if nothing detected.
- `panel`: toggles a draggable fixed panel with paste input, mirror rows and "+ add mirror".
- Triggers: menu command, Alt+U (ignored in input/textarea), floating chip.

Custom mirror names come from the template hostname.
