# spaceapp #429 — PR draft

## Proposed PR title

Add Cursor and GitHub Copilot to the pinned CLI inventory

## Proposed PR body

Closes #429.

`docs/cli-providers.md` listed the pinned versions for the npm CLIs but left out Cursor and GitHub Copilot, even though `provider install` pins both. This adds both rows to the Pinned inventory table, with the versions taken from `deploy/docker/provider-install.mjs`. Cursor goes in as agent archive `2026.07.23-e383d2b`, pinned by SHA-256 checksum. GitHub Copilot goes in as `@github/copilot@1.0.78`.

The sentence about the Cursor archive at the top of the page now points at the table.

The table now also lists Autohand (`autohand-cli@0.9.3`) and Claude Code (`@anthropic-ai/claude-code@2.1.301`), so it matches every entry in the `providers` object. Autohand is in the installer today even though the maintainer note on the issue says Autohand support will be dropped; the row documents what `provider install` pins now, and removing Autohand from the installer is the maintainer's planned code change. Claude Code keeps its own section below the table too, since it is owner-installed and not part of the published image; the new row points at that section.

The Autohand row uses `provider-dependent` for owner setup. That is the wording the README uses for these CLIs and the fallback the issue allows when the exact sign-in flow is not stated in the repo.

## Diff summary

- Files changed: 1 (`docs/cli-providers.md`)
- Lines: 6 insertions, 1 deletion
- Patch: `~/workspace/claude-oss-100/builds/spaceapp-429/spaceapp-429.patch` (31 lines, `git diff` vs base `6773317`, branch `docs-429-pinned-cli-inventory` in `~/workspace/claude-oss-100/.scratch/spaceapp-469-head`)
- Change: added Cursor, GitHub Copilot, Autohand and Claude Code rows to the Pinned inventory table; the line 8 sentence about the Cursor archive now reads "pinned by checksum (see the table below)". The Claude Code row points at the existing "Owner-installed Claude Code" section. PR title unchanged.

## How the versions were verified (nothing invented)

- Copilot: `deploy/docker/provider-install.mjs` line 14 pins `@github/copilot@1.0.78`; `deploy/docker/provider-locks/copilot.json` resolves `@github/copilot` to `1.0.78`.
- Cursor: `deploy/docker/provider-install.mjs` has no npm package for Cursor. It downloads the agent archive from `https://downloads.cursor.com/lab/2026.07.23-e383d2b/linux/<arch>/agent-cli-package.tar.gz` and refuses any archive whose SHA-256 does not match the pinned hashes in the same file. `THIRD_PARTY_NOTICES.md` line 38 names the same build: Cursor CLI `2026.07.23-e383d2b`, package `@anysphere/agent-cli-runtime`. The row states the build and the checksum pin, not a package version, because the repo pins an archive, not an npm version.
- Owner setup: the repo states no per-CLI sign-in flow for Cursor or Copilot. README line 137 groups them under "Provider-dependent: an account login or API credentials", and the issue allows `provider-dependent` as the fallback. Both rows use it.
- Scope, stated in the PR body: Autohand is in the `providers` object and is documented now because the installer still pins it; the maintainer note on the issue says Autohand support will be dropped and they will remove it from the installer themselves. Claude Code is in the `providers` object and now has a table row pointing at its own "Owner-installed Claude Code" section below the table, since it is owner-installed and not part of the published image.

## Test evidence

- Re-vet, Dec 6 2026: `cd ~/workspace/claude-oss-100 && python3 vet.py oll4com/spaceapp#429` returned state open, assignees [], labels [documentation, good first issue], closed_by_prs 0, comments 1 (the maintainer scope note), claim_flags [].
- CONTRIBUTING.md read first: DCO sign-off required on every commit (`git commit -s`), no CLA, no AI-use rule, base branch main, tests `npm test`, monorepo needs Node >=26.13 and <27, npm, Linux reference environment.
- System node was v24.22.1, below the required range. Installed a user-local Node v26.13.0 from the official tarball at `~/.local/node26/node-v26.13.0-linux-x64` (bin reports `v26.13.0`, npm `11.20.0`). No system node was changed.
- Adjacent test file, run with Node 26.13.0: `node --test scripts/tests/provider-install.test.mjs` — 3 pass, 0 fail. This file tests the pinning code the doc now mirrors, including the Cursor checksum refusal and the lockfile-per-provider rule.
- Full suite attempt: `node --test scripts/tests/public-suite.test.mjs` without `npm ci` failed at load with `ERR_MODULE_NOT_FOUND` (workspace deps not installed in the fresh clone). A full `npm ci` then completed cleanly: `ELECTRON_SKIP_BINARY_DOWNLOAD=1 npm ci --no-audit --no-fund` with Node 26.13.0, exit 0 (only install-script warnings for esbuild, node-pty, protobufjs, which npm 11 blocks by default).
- Full `npm test` (which is `npm run test:public`: public suite, then a build of every workspace, then every workspace suite): NOT RUN. It was started after `npm ci` and ran for about 37 minutes without finishing, stuck in a workspace `vitest run --maxWorkers=2` phase with little CPU use and worker processes cycling. The run was stopped at the parent's wrap-up nudge and its processes were killed, so no exit code or tail exists. No test in the repo reads the changed doc, so the full suite would have been a general regression check only.
- Markdown check: every table row in the edited table (lines 35-44) has 4 pipe characters, so 3 columns, matching the header. The added rows were read back in the file after the edit.
- No test in the repo reads `docs/cli-providers.md` or asserts on the Pinned inventory table (grep over `scripts/tests/`, `apps/api/tests/`, `apps/web/tests/` found no match). The full `npm test` run is therefore a general regression check, not a check of this doc change.
- No commit was made, nothing was pushed, no PR was opened, no issue comment was posted. DCO sign-off will be needed at commit time (`git commit -s`); no git identity is configured in the scratch clone yet.

## AI-writing-ban sweep (title and body)

Checked by hand against the ban list. No em dashes. None of these words appear: additionally, delve, crucial, pivotal, intricate, tapestry, testament, underscore, vibrant, meticulous, bolstered, garner, landscape, enduring, robust, showcase, enhance, foster, highlight, interplay, valuable, or "key" as an adjective. No "Not just X but also Y" parallelisms. No rule-of-three adjective stacks. No Title Case headings. No inline-header bullet lists. No chat filler.

## Gaps

- Full `npm test`: NOT RUN. It ran about 37 minutes after `npm ci` without finishing (workspace vitest phase, little CPU use, workers cycling) and was stopped at wrap-up. The only test evidence is the provider-install test file (3 pass) plus the table-structure check. No test in the repo reads the changed doc, so the full suite would have been a general regression check only.
- The Cursor row gives the archive build `2026.07.23-e383d2b` and the checksum pin, not a version number, because the repo has no Cursor package version. If a reviewer wants the short SHA-256 hashes in the doc too, that is a follow-up, not something this draft adds.

---

## Fix round — CodeRabbit review on live PR #469 (Dec 8, 2026)

CodeRabbit review id 6244583260, COMMENTED, Dec 8, 2026, 08:16:25 PT. Substance:
the inventory table does not list every installer entry. Asks to either add the
`autohand-cli@0.9.3` row or remove Autohand from providers in the same change,
and add a "Claude Code (owner-installed)" row for `@anthropic-ai/claude-code@2.1.301`
pointing at the existing section. Also flags the failed pre-merge check
"Linked Issues check" with the same asks.

Decision (parent): add both rows, do not remove Autohand from providers.

Verified first:
- `deploy/docker/provider-install.mjs` line 13 pins `autohand-cli@0.9.3`;
  line 16 pins `@anthropic-ai/claude-code@2.1.301`. Both versions match the
  CodeRabbit asks exactly.
- Issue #429, comment id 7451781666 by oll4com, Dec 6, 2026: "we are dropping
  Autohand support, so any PR for this issue only needs to document Cursor and
  Copilot in `docs/cli-providers.md` (we will also remove `autohand` from
  `deploy/docker/provider-install.mjs`)." The maintainer note is real, and the
  PR body now says so plainly: the Autohand row documents what the installer
  pins today; the removal from the installer is the maintainer's planned code
  change, not this PR's job. The parent decision stands: do not remove
  Autohand from providers here.
- Issue #429 acceptance criterion: "The table lists every entry in the
  `providers` object". With the two new rows the table now matches the
  `providers` object exactly (OpenCode, Cursor, Autohand, Codex, Gemini,
  Qwen, Kimi, Grok, Copilot, DeepSeek, Claude Code).
- The `#owner-installed-claude-code` anchor follows GitHub's heading
  algorithm (verified by computing the slug); the section heading is
  "Owner-installed Claude Code".

What changed in this round (worktree `~/workspace/claude-oss-100/.scratch/spaceapp-469-head/`
at PR head `3f321e7`, branch `docs-429-pinned-cli-inventory`):
- Added the Autohand row after Cursor, `provider-dependent` setup per the
  issue fallback.
- Added the Claude Code (owner-installed) row at the end of the table,
  pointing at the existing section.
- Regenerated the full PR patch vs base `6773317`: 1 file, +6/-1, 31 lines.
  `git apply --check` clean on a fresh worktree at `6773317`; applied result
  byte-identical to the worktree.
- Table structure re-checked: every row has 4 pipe characters (3 columns).
- Adjacent test file re-run with Node 26.13.0:
  `node --test scripts/tests/provider-install.test.mjs` — 0 fail. No test in
  the repo reads `docs/cli-providers.md`.
- PR title unchanged. PR body updated (see above). Nothing pushed to the PR
  branch yet; parent handles submit after Gemini re-verification.
