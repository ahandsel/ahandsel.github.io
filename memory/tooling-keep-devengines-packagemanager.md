# Never delete the devEngines.packageManager block

* Type: Tooling
* Added: 2026-08-28
* Source: owner decision (2026-08-28 session); `npm install --dry-run` tests with and without the block; `npm install` re-test with npm 11.20.0 and `onFail: download` on 2026-11-16

Never delete the `devEngines.packageManager` block (`name: pnpm`, the pinned `version`, and `onFail: download`) from `package.json`.
Older pnpm versions printed `[WARN] Cannot use both "packageManager" and "devEngines.packageManager"` on every command, which made the block look like clutter; pnpm 12.20.0 does not print it.

The block is the only guard that makes npm fail in this pnpm-only repository.
npm 10.9 and later enforces `devEngines` and fails with `EBADDEVENGINES` when the declared package manager is not npm; without the block, `npm install` succeeds and desyncs `pnpm-lock.yaml`, which breaks the deploy workflow.
npm 11.20.0 still fails with `EBADDEVENGINES` when `onFail` is `download`.
`engine-strict` does not help because npm ignores `engines.pnpm`.
The guard protects against any workflow under `.github/workflows/` or any agent that reaches for npm instead of pnpm.

Also keep the `packageManager` field: the workflows read the pnpm version from it (`jq -r '.packageManager' package.json`).
Both fields stay, and they name the same exact pnpm version.
The block's `version` with `onFail: download` makes pnpm download and switch to that version, so the `packageManager` pin takes effect.
When you bump pnpm, update both fields, because `devEngines.packageManager` takes precedence over `packageManager`.
