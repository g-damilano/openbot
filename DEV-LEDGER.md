# OpenBot development ledger

Purpose: record every development edit we make to OpenBot, so nothing is lost
when the app updates, and so each edit can be re-injected after an update if
it is still applicable.

- Upstream repo: https://github.com/nightly-labs/openbot (remote `origin`)
- Our fork (where our work lives): https://github.com/g-damilano/openbot (remote `fork`)
- Rule: never commit our work to `main`. Every fix goes on its own branch in
  the fork and ships as a PR.
- Source checkout: `C:/Users/giaco/OpenBot/Shared/openbot-src`
- Patch workspace: `C:/Users/giaco/OpenBot/Shared/asar-patch`
- Sandbox install: `C:/Users/giaco/OpenBot/Shared/openbot-sandbox`

## Sandbox baseline (verified 2026-12-12)

| Item | Value |
|---|---|
| Sandbox version | 0.87.0 |
| app.asar SHA-256 | af734d8d748c9e51c92b5a7d3ef963392a3d275d619acbebf8462855b7e312a4 |
| Identical to | `asar-patch/git-config-patched.asar` (byte-for-byte) |
| exe re-hashed | 2026-12-11 23:39 (after the git-config splice) |

To re-measure: `sha256sum C:/Users/giaco/OpenBot/Shared/openbot-sandbox/resources/app.asar`

If the hash changes, the update replaced our splices. Follow "Re-injection
after an update" below.

## Our fixes (all on branches in the fork, none on main)

| Fix | Branch | Commit | Files | PR (nightly-labs/openbot) | Status |
|---|---|---|---|---|---|
| GIT_CONFIG_PARAMETERS injection blowup (E2BIG) | `fix/git-config-parameters-blowup` | 6415c508 | src/main/github-connector-service.ts | #29211 | OPEN; spliced into sandbox 2026-12-11 |
| Marketplace account rename (incl. first account) | `fix/rename-all-mcp-accounts` | 87dad2ba | packages/ui/src/features/settings/marketplace-plugins.ts, src/renderer/src/features/settings/marketplace-controller.ts | #28241 | OPEN; spliced into sandbox 2026-12-10 |
| Slack DM places in Slack adapter | `feat/slack-dm-place-support` | 21a4cc5e | src/backend/messaging/slack/slack-driver.ts | #27618 | OPEN; backend fix (not a renderer splice) |
| messaging_history thread of a named place | `fix/thread-read-named-place` | f30fef0a | src/backend/messaging/{messaging-service,messaging-threads,messaging-tools}.ts | #27241 | CLOSED unmerged; branch kept in the fork |

Every branch above is pushed to `fork`, so the code survives any local
cleanup or update.

## Sandbox patch history (spliced chunks, with backups)

| Date | Patch | Backup taken first | Result |
|---|---|---|---|
| 2026-12-09/10 | Gmail/DM index patch | app-asar-backup-before-gmail.asar | dm-patched.asar, dm-patched2.asar |
| 2026-12-10 | rename-all accounts chunks (idx-rename-all.js, mm-rename-all.js) | app-asar-backup-before-rename.asar + exe-backup-before-rename.exe | gmail-patched.asar |
| 2026-12-11 | GIT_CONFIG_PARAMETERS idempotent injection | app.asar.pre-gitconfig.bak | git-config-patched.asar (current install) |

## Re-injection after an update

1. Detect: compare the current app.asar hash with the baseline above. A change
   means the update replaced our splices.
2. For each fix: check whether upstream already contains it (`git fetch origin
   main`, then inspect the code or `git cherry`). If yes, the fix is no longer
   applicable: drop it and note that here.
3. If still applicable, rebuild from source: check out the fix branch in
   `openbot-src`, and re-splice the changed chunk into the new app.asar using
   the "OpenBot sandbox build patching" skill (the asar-patch workspace has
   @electron/asar). Re-hash the exe afterwards.
4. Verify: 0 integrity errors in the sandbox logs, behavior check, then update
   the baseline table in this ledger.
5. If a fix cannot be re-applied cleanly on the new version, report it instead
   of forcing it.

## Update guard

A routine ("OpenBot sandbox update guard") checks the app.asar hash daily and
starts this re-injection flow when the hash changes.