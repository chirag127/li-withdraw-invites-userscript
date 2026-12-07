---
type: Architecture
description: Structure and runtime flow of the single-file withdraw-invites userscript.
tags: [userscript, linkedin, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `li-withdraw-invites.user.js` (v1.0.0). `@match https://www.linkedin.com/mynetwork/*`, `@grant none`, `@noframes`, `document-idle`.
- A blue chip (bottom right) or Alt+W toggles a draggable panel. Alt+W is ignored while focus is in an input or textarea.
- `invites()` scans all buttons whose text is exactly "withdraw" (case-insensitive). It walks up to 5 parents to find an `/in/` profile link for the name.
- `run(dry)`: dry run lists rows as "would withdraw". Real run asks one `confirm()`, then clicks each button, waits 220 ms, clicks a Withdraw button in the dialog (`div[role=dialog]` or `.artdeco-modal`), waits 180 ms, then 180-400 ms jitter.
- Stop sets a flag checked between invites. Rows whose button is detached are marked "gone".

## Gotchas

- Despite the code comment, there is no check that the row left the DOM. Every clicked row is marked "withdrawn".
- The `fail` counter is never incremented.
- `ROW_SEL` and `BTN_TEXTS` are declared but unused.
- Processing is sequential, not concurrent.
