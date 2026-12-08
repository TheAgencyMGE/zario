# nanocoder #2664 — Markdown table rows with extra or missing cells

- Issue: https://github.com/Nano-Collective/nanocoder/issues/2664 — "[Bug] Markdown table rows with extra or missing cells add an unlabeled column or merge cells"
- Repo: Nano-Collective/nanocoder, TypeScript, Node 22+, pnpm 11.0.9 via Corepack
- Base commit: `b8c8902` (main, "feat(conversation): preserve the stable prefix when compacting history (#2651)")
- Status: built and tested. NOT submitted, no PR opened, no comment posted. A separate browser task is posting the claim comment.
- Vetting: issue re-verified clean Dec 8, 2026, 01:15 PT (open, no assignees, 0 closing PRs, 0 comments, no claim flags). Claim comment required by CONTRIBUTING before work; the browser task is handling it.

## What changed

`parseMarkdownTable` in `source/markdown-parser/table-parser.ts` passed each row to cli-table3 as-is. A row with more cells than the header drew an extra unlabeled column, and a short row in that widened table had its last cell span the extra columns. Per GFM the header defines the column count: extra cells are ignored, missing cells are empty.

Fix (in the parser, one place, before any width math or `table.push`): each data row is truncated to the header length and padded with empty strings up to it.

```ts
// GFM: the header defines the column count. Ignore extra cells and pad
// missing ones with empty strings, so every row draws with the same
// columns instead of adding an unlabeled column or spanning cells.
const dataRows = rows.slice(2).map(row => {
	const cells = row.map(cell => cleanCell(cell));
	while (cells.length < header.length) cells.push('');
	return cells.slice(0, header.length);
});
```

## Files

Patch: `nanocoder-2664.patch` (99 lines, 3 files, +70/-1). Applies cleanly to base `b8c8902` (verified with `git apply --check` in a fresh worktree).

| File | Change |
|---|---|
| `source/markdown-parser/table-parser.ts` | +9/-1, the normalize step above |
| `source/markdown-parser/table-parser.spec.ts` | +57, 5 new tests |
| `.changeset/table-row-column-count.md` | +5, new patch changeset (required by the repo; package `"@nanocollective/nanocoder"`, ends "Closes #2664.") |

No CLA, no DCO, no AI-use rule in CONTRIBUTING. Base branch main. AVA tests live in `.spec.ts` files alongside source. Biome format: tabs, single quotes, semicolons.

## Tests

Focused suite, `pnpm run test:ava source/markdown-parser/table-parser.spec.ts`: **26 pass, 0 fail** (21 pre-existing + 5 new).

New tests:
1. Extra cells ignored: `| 1 | 2 | 3 |` under a 2-column header renders `[['A','B'],['1','2']]`.
2. Missing cells padded: `| x |` renders `[['A','B'],['x','']]`.
3. The exact table from the issue (extra row + short row) renders as a two-column table.
4. A row with exactly the header count is unchanged.
5. An empty row renders as empty cells.

Negative control (fix stashed, tests kept): exactly the 2 tests that reproduce the issue fail ("ignores extra cells beyond the header", "normalizes rows from the reported example"); the other 24 pass. Fix restored, 26/26 pass again.

Honest note on tests 2, 4, 5: they pass on the unpatched code too. Test 2 passes unpatched because cli-table3 already pads a short row when no other row widened the table; the short-row breakage only shows once an extra-cell row widens it, which test 3 covers. Tests 4 and 5 are regression guards pinning correct behavior. The two failing-without-the-fix tests are the true repro tests.

Reproduction confirmed before the fix with a live probe: the extra-cell table rendered a third unlabeled column (`│   │` header, `│ 3 │` cell); after the fix it renders two columns.

## Full gate

`pnpm test:all` (`./scripts/test.sh`): **GATE EXIT 1**. Format, types (`tsc --noEmit` + vscode types), and lint all pass with this change. AVA fails: 31 tests failed, 35 skipped, 57 remained pending after a timeout. The gate stops at the first failure (`set -e`), so knip, audit, and semgrep never ran.

All 31 AVA failures are pre-existing, proven by a clean-tree control: with this change stashed, the same 9 spec files fail with the identical 31 tests (verified by diffing the failure lists, `clean-tree-control.log`). Breakdown:

- 20 in `source/cli-integration.spec.ts`: they run `node dist/cli.js`, and `dist/` was never built in this clone. The gate does not build before AVA. Nothing to do with this change.
- 3 in `source/services/bash-executor-sandbox.spec.ts`: bubblewrap cannot create a user namespace in this VM.
- 2 in `source/services/auto-commit.spec.ts` (git commit failure paths).
- 1 in `source/review/review-context.spec.ts`, 1 in `source/stats/storage.spec.ts`, 1 in `source/vscode/discovery.spec.ts`, 1 in `source/tools/file-ops/write-file.spec.tsx`, 1 in `source/tools/git/utils.spec.ts`, 1 in `scripts/update-homebrew-formula.spec.ts` (update script exits 127, network/download dependent).

None of the 31 touches table parsing. The 57 pending-after-timeout tests are an AVA timeout on this 1.5-CPU VM, also unrelated.

## Exact PR title

```
fix(markdown): ignore extra table cells and pad missing ones
```

Title convention from recent merged fixes in the clone log: `fix(markdown): preserve generic types and inline code in table cells (#2543)`, `fix: preserve escaped pipes in markdown tables (#2539)`. The `(#NNNN)` suffix is added at squash-merge; the PR itself carries no number.

## Exact PR body

```
Closes #2664

## What and why

`parseMarkdownTable` passed each row to cli-table3 as-is, so a row with more cells than the header drew an extra unlabeled column, and a short row in that table had its last cell span the extra columns. Per GFM the header defines the column count: extra cells are ignored and missing cells are empty. The parser now truncates each data row to the header length and pads shorter rows with empty strings before pushing them to cli-table3.

## How I tested it

- `pnpm run test:ava source/markdown-parser/table-parser.spec.ts`: 26 pass, 0 fail (5 new tests).
- New tests: a row with extra cells renders only the header columns; a row with missing cells renders an empty cell; the exact table from the issue renders as a two-column table; a row with exactly the header count is unchanged; an empty row renders as empty cells.
- Negative control: with the fix stashed, the two tests that reproduce the issue fail and the other 24 pass.
- `pnpm test:format`, `pnpm test:types`, `pnpm test:lint`: all pass.
- Full gate `pnpm test:all`: 31 tests fail in AVA, all pre-existing on the clean tree (same 31 fail with this change stashed, including 20 CLI integration tests that need a built `dist/cli.js`, which the gate does not build). Knip, audit, and semgrep did not run because the gate stops at the first failure.
```

## Notes for submission

- The claim comment on #2664 is being posted by a separate browser task. Confirm it is live before opening the PR.
- Do NOT Gemini-verify this patch yet in this build step; the browser submission task runs Gemini verification on the exact final patch in a new chat before submitting, per the auto-submit gate. The patch file above is the exact final patch.
- Environment notes: the first `pnpm test:all` run was lost to a runtime restart (0-byte log, no result); the global pnpm install was wiped by the same restart and was reinstalled (11.0.9). The rerun completed and is saved in `gate.log`. The clone's `.git/config` was sanitized by the runtime (`config.untrusted.*`); git still works.
- Logs in this directory: `gate.log` (full gate output), `clean-tree-control.log` (clean-tree run of the 9 failing spec files).
