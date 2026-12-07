---
type: Playbook
description: Local checks for the userscript with healthy output.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```
node --check tiktok-india-unlock.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Copies match

```
cmp tiktok-india-unlock.user.js tiktok-india-unlock-userscript.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

No test suite exists. Live behavior needs a manual check on a matching page.
