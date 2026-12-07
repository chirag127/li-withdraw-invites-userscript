> Maintained in [chirag127/li-withdraw-invites-userscript](https://github.com/chirag127/li-withdraw-invites-userscript). [Install](https://raw.githubusercontent.com/chirag127/li-withdraw-invites-userscript/main/li-withdraw-invites.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# LinkedIn Withdraw Invites

Withdraws pending invitations in bulk with a dry run, confirm and per-invite log.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/li-withdraw-invites-userscript/main/li-withdraw-invites.user.js
```

## Usage

Open Manage invitations → Sent, press the ↩ chip (Alt+W), Dry run first, then Withdraw.

## Limits

- Driven through the UI because no stable endpoint exists
- One page at a time
- LinkedIn may rate-limit after a few hundred

## Risk

Gray: bulk write on your own account.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).

## Run and test locally

No build and no dependencies. The only offline check is a syntax check:

```
node --check li-withdraw-invites.user.js
```

Healthy output is empty with exit code 0.

## Configuration

None. Selectors and delays are constants inside the script.

## Project layout

- `li-withdraw-invites.user.js`: the userscript (product).
- `li-withdraw-invites-userscript.user.js`: byte-identical copy.
- `okf/`: knowledge bundle (architecture, commands, decisions).
- `AGENTS.md`: agent rules.
