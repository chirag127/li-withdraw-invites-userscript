---
type: Reference
description: Local checks and in-page controls for the withdraw-invites userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (verified 2026-12-07, Node v26.14.0)

```
node --check li-withdraw-invites.user.js
```

Healthy output: nothing printed, exit code 0.

## Copy check (verified 2026-12-07)

```
cmp li-withdraw-invites.user.js li-withdraw-invites-userscript.user.js
```

Healthy output: nothing printed, exit code 0.

## In-page controls

- Chip or Alt+W: toggle panel.
- Dry run: status shows `dry run: N invite(s)`.
- Withdraw: confirm dialog, then status `withdrawn N`.
- Stop: halts after the current invite.
- With no invites, status says to open Manage invitations, Sent.

Live behavior was not tested; it performs account changes.
