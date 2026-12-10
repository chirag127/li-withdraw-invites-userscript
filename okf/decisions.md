---
type: Reference
description: Design decisions evident in the withdraw-invites userscript code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Drive the UI, not an API. The code comment says LinkedIn has no stable public withdraw endpoint and the Voyager shape changes.
- Dry run first, then one `confirm()`, then execute. This gates account writes.
- Sequential with randomized delays to pace writes.
- Single file, no build, no dependencies; update URLs point at raw `main`.
- One copy only (2026-12-10). The byte-identical `li-withdraw-invites-userscript.user.js` was removed. Both copies already set `@updateURL` and `@downloadURL` to `li-withdraw-invites.user.js`, so installed users keep updating.
