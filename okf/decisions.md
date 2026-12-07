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
- Two identical .user.js files are tracked. Why is unclear [GUESS: legacy install URL].
