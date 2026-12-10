---
type: Reference
description: Design decisions evident in the userscript code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Handoff, not tunnel: a userscript cannot run on a domain that never loads.
- Mirrors are editable templates because mirrors die often.
- Single file, no build. Bump @version; @updateURL and @downloadURL point at raw main.
- Links open with `noopener`.
- Alt+U is ignored while typing in inputs.
- Only `tiktok-india-unlock.user.js` is tracked. It is the @updateURL and install target. The byte-identical `tiktok-india-unlock-userscript.user.js` copy was removed on 2026-12-10.
