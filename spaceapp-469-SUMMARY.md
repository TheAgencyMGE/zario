# spaceapp #429 — PR draft

## Proposed PR title

Add Cursor, Autohand, GitHub Copilot and Claude Code to the pinned CLI inventory

## Proposed PR body

Closes #429.

The Pinned inventory table listed only some of the CLIs `provider install` pins. This adds the four missing rows, with versions taken from `deploy/docker/provider-install.mjs`: Cursor as agent archive `2026.07.23-e383d2b`, pinned by SHA-256 checksum; Autohand as `autohand-cli@0.9.3`; GitHub Copilot as `@github/copilot@1.0.78`; Claude Code as `@anthropic-ai/claude-code@2.1.301`.

The rows sit in the same order as the `providers` object in `provider-install.mjs`, with OpenCode first as the CLI shipped in the image. The sentence about the Cursor archive at the top of the page now points at the table.

Cursor and Copilot use `provider-dependent` for owner setup. That is the wording the README uses for CLIs with no stated sign-in flow in the repo. Autohand uses the same wording as the fallback the issue allows, since the repo states no sign-in flow for it.

Claude Code is owner-installed: its lockfile ships in the image, but the package is downloaded by the owner's `provider install claude` command, not shipped in the image. Its row points at the Owner-installed Claude Code section below the table, and the intro now says so. The maintainer note on the issue says Autohand support will be dropped and they will remove it from the installer themselves; the row documents what `provider install` pins today.

## Diff summary

- Files changed: 1 (`docs/cli-providers.md`)
- Lines: 8 insertions, 1 deletion
- Patch: `~/workspace/claude-oss-100/builds/spaceapp-429/spaceapp-429.patch` (33 lines, `git diff` vs base `6773317`, branch `docs-429-pinned-cli-inventory` in `~/workspace/claude-oss-100/.scratch/spaceapp-469-head`)
- Change: added Cursor, GitHub Copilot, Autohand and Claude Code rows to the Pinned inventory table, in `providers` object order (Cursor, Codex, Gemini, Qwen, Kimi, Grok, Autohand, Copilot, DeepSeek, Claude Code, with OpenCode first); the line 8 sentence about the Cursor archive now reads "pinned by checksum (see the table below)" and a sentence now says Claude Code is owner-installed (lockfile ships in the image, package downloaded by the owner's install command). The Claude Code row points at the existing "Owner-installed Claude Code" section. PR title updated to cover all four rows.
- DCO: the commit that carries this patch will be made with `git commit -s`, so the sign-off trailer is on the commit, not visible in the raw diff.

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

---

## Gemini fix round (Dec 8, 2026) — FAIL chat https://gemini.google.com/app/634e9ebf38b2d69b

Every finding checked against the files at the exact base commit `6773317`
(fresh worktree `/tmp/spaceapp-base-6773317`) before fixing.

- (a) Title outdated (says only Cursor and Copilot, diff adds four rows).
  REAL. Retitled: "Add Cursor, Autohand, GitHub Copilot and Claude Code
  to the pinned CLI inventory".
- (b) Body contradicts itself ("adds both rows" vs "also lists Autohand
  and Claude Code"). REAL. Body rewritten from scratch, one consistent
  account of all four rows (see above).
- (c) `provider-dependent` explained only for Autohand. REAL. Body now
  explains it once: Cursor and Copilot use the README wording (README
  line 137 names both in the Provider-dependent list); Autohand uses the
  same wording as the fallback the issue allows, since the repo states no
  sign-in flow for it. Checked: Autohand appears nowhere in README.md or
  docs/ at base, so the body no longer claims the README covers it.
- (d) Intro ("Each npm-installed CLI comes from a lockfile shipped in the
  image") vs Claude Code owner-installed. PARTLY REAL. The lockfile claim
  is accurate: `deploy/docker/provider-locks/claude.json` ships in the
  image, and install copies it at install time
  (`provider-install.mjs:63`). What is not in the image is the package
  itself. Fixed by adding one sentence to the intro: Claude Code is
  owner-installed, its lockfile ships in the image, but the package is
  downloaded by the owner's `provider install claude` command.
- (e) Claude Code row repeats "owner-installed" three times. REAL.
  Trimmed: runtime cell is now just "Claude Code"; the setup cell keeps
  "owner-installed" once plus the section link.
- (f) New-row ordering unexplained. REAL. Rows reordered to match the
  `providers` object order exactly: Cursor, Codex, Gemini, Qwen, Kimi,
  Grok, Autohand, Copilot, DeepSeek, Claude Code, with OpenCode first.
  Autohand moved from after Cursor to after Grok.
- (g) Autohand vs maintainer note (dropping Autohand). Kept: the body
  still discloses it plainly and short.
- (h) Versions / SHA-256 / "matches every entry" claims. RE-VERIFIED at
  base `6773317`: `provider-install.mjs` line 7 cursor archive
  (`2026.07.23-e383d2b`, line 54 URL), line 13 autohand
  `autohand-cli@0.9.3`, line 14 copilot `@github/copilot@1.0.78`, line 16
  claude `@anthropic-ai/claude-code@2.1.301`. Providers order (lines
  6-16): cursor, codex, gemini, qwen, kimi, grok, autohand, copilot,
  deepseek, claude. OpenCode is not in the `providers` object; it is the
  CLI shipped in the image, so the table lists it first and then every
  providers entry in order. Lockfiles exist for all of them in
  `deploy/docker/provider-locks/` (including `claude.json`).
- (i) DCO sign-off not visible in a raw diff. Noted in the diff summary
  above: the commit will carry `git commit -s`. Nothing to change in the
  patch itself.
- Patch regenerated vs base `6773317`: 1 file, +8/-1, 33 lines.
  `git apply --check` clean on a fresh worktree at `6773317`; applied
  result byte-identical to the worktree file. Table structure re-checked:
  every row has 4 pipe characters (3 columns).
- Provider-install test re-run at base with Node 26.13.0:
  `node --test scripts/tests/provider-install.test.mjs` — 3 pass, 0 fail.
