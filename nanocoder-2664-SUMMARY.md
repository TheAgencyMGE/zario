# nanocoder #2664 — Markdown table rows with extra or missing cells

- Issue: https://github.com/Nano-Collective/nanocoder/issues/2664 — "[Bug] Markdown table rows with extra or missing cells add an unlabeled column or merge cells"
- Repo: Nano-Collective/nanocoder, TypeScript, Node 22+, pnpm 11.0.9 via Corepack
- Base commit: `b8c8902` (main, "feat(conversation): preserve the stable prefix when compacting history (#2651)")
- Status: built and tested. NOT submitted, no PR opened. Maintainer akramcodez assigned #2664 to Ryan on Dec 8, 2026 after Ryan claimed it (per memory index); still confirm the claim comment is live before opening the PR.
- Vetting: issue re-verified clean Dec 8, 2026, 01:15 PT (open, no assignees, 0 closing PRs, 0 comments, no claim flags). Claim comment required by CONTRIBUTING before work; the browser task is handling it.

## What changed

`parseMarkdownTable` in `source/markdown-parser/table-parser.ts` passed each row to cli-table3 as-is. A row with more cells than the header drew an extra unlabeled column, and a short row in that widened table had its last cell span the extra columns. Per GFM the header defines the column count: extra cells are ignored, missing cells are empty.

Fix (in the parser, one place, before any width math or `table.push`): each data row is truncated to the header length before cleaning, then padded with empty strings up to it.

```ts
// GFM: the header defines the column count. Ignore extra cells and pad
// missing ones with empty strings, so every row draws with the same
// columns instead of adding an unlabeled column or spanning cells.
const dataRows = rows.slice(2).map(row => {
	// Truncate before cleaning, so extra cells are never processed.
	const cells = row.slice(0, header.length).map(cell => cleanCell(cell));
	while (cells.length < header.length) cells.push('');
	return cells;
});
```

Fix round, Dec 8, 2026: the first version cleaned every cell and then sliced the extras off (`row.map(cleanCell)` before `.slice(0, header.length)`). The new order slices first, so extra cells are never cleaned. The tests were also reworked: the padding test and the empty-row test now fail without the fix, and three edge tests were added. See "Fix round" below.

## Files

Patch: `nanocoder-2664.patch` (136 lines, 3 files, +107/-1). Applies cleanly to base `b8c8902` (verified with `git apply --check` in a fresh worktree, and applied there with matching stats).

| File | Change |
|---|---|
| `source/markdown-parser/table-parser.ts` | +9/-1, the normalize step above |
| `source/markdown-parser/table-parser.spec.ts` | +93, 7 new tests |
| `.changeset/table-row-column-count.md` | +5, new patch changeset (required by the repo; package `"@nanocollective/nanocoder"`, ends "Closes #2664.") |

No CLA, no DCO, no AI-use rule in CONTRIBUTING. Base branch main. AVA tests live in `.spec.ts` files alongside source. Biome format: tabs, single quotes, semicolons.

## Tests

Focused suite, `pnpm run test:ava source/markdown-parser/table-parser.spec.ts`: **28 pass, 0 fail** (21 pre-existing + 7 new).

New tests:
1. Extra cells ignored: `| 1 | 2 | 3 |` under a 2-column header renders `[['A','B'],['1','2']]`.
2. Missing cells padded: under a 3-column header, a wide row (`| 1 | 2 | 3 | 4 |`) plus `| x |` renders `[['A','B','C'],['1','2','3'],['x','','']]`. The wide row matters: a short row on its own is padded by cli-table3, so the padding only shows once another row has widened the table. This test is two cells short, so it also covers multiple missing cells.
3. The exact table from the issue (extra row + short row) renders as a two-column table.
4. A row with exactly the header count is unchanged.
5. A short empty row renders as empty cells: `|   |` splits to a single empty cell, and with a wide row above it renders `[['A','B'],['1','2'],['','']]`.
6. Several extra cells ignored: `| 1 | 2 | 3 | 4 | 5 |` under a 2-column header renders `[['A','B'],['1','2']]`.
7. A very long extra cell is ignored: `| 1 | 2 | xxxx... (60 x's) |` renders `[['A','B'],['1','2']]`, the 60-character string does not appear in the output, and every output line is at most 80 characters.

With the fix removed and the tests kept, exactly 6 of the 7 new tests fail ("ignores extra cells beyond the header", "pads rows with missing cells", "normalizes rows from the reported example", "renders a short empty row as empty cells", "ignores several extra cells in one row", "ignores a very long extra cell"); the other 22 pass. The one new test that passes without the fix is the exact-header-count guard, which never needed the fix. Fix restored, 28/28 pass again.

Reproduction confirmed before the fix with a live probe: the extra-cell table rendered a third unlabeled column (`│   │` header, `│ 3 │` cell), and the short row rendered as one wide empty cell across the B column and the extra column (the divider between them is gone in the `│ x │` line). After the fix it renders two columns.

## Full gate

`pnpm test:all` (`./scripts/test.sh`): **GATE EXIT 1** on the earlier run. Format, types (`tsc --noEmit` + vscode types), and lint all pass with this change. AVA fails: 31 tests failed, 35 skipped, 57 remained pending after a timeout. The gate stops at the first failure (`set -e`), so knip, audit, and semgrep never ran.

This fix round did NOT re-run the full gate. It did run `pnpm run build`, which passes and writes `dist/cli.js` (65,143 bytes). The first build attempt failed only because `pnpm` was not on PATH in that shell; with PATH set it passes. Format, types, and lint were re-run this round and pass. The 31 pre-existing AVA failures below are from the earlier run and its clean-tree control, not re-proven this round.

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

`parseMarkdownTable` passed each row to cli-table3 as-is. A row with more cells than the header drew an extra column with an empty header, and a short row in that table had its last cell stretch across the extra columns. The header sets the column count, so the parser now cuts each data row to the header length and fills short rows with empty strings before it works out widths or draws the table.

## How I tested it

- `pnpm run test:ava source/markdown-parser/table-parser.spec.ts`: 28 pass, 0 fail. That is 21 tests that were already there plus 7 new ones.
- The new tests cover a row with extra cells, a row that is two cells short under a three-column header, the exact table from the issue, a row with the exact header count, a one-cell empty row, a row with three extra cells, and a row with a 60-character extra cell that must not show up or widen the table.
- With the fix removed, 6 of the 7 new tests fail and the rest pass. The one that still passes checks a row with the exact header count, which never needed the fix.
- `pnpm run test:format`, `pnpm run test:types`, and `pnpm run test:lint` all pass. `pnpm run build` passes and writes `dist/cli.js`.
- I did not run the full `pnpm test:all` gate this round. The earlier run failed in AVA with 31 tests that also fail on the clean tree, including 20 CLI integration tests that need a built `dist/cli.js`. The gate stops at the first failure, so knip, audit, and semgrep did not run in that earlier run.
```

## Fix round (Dec 8, 2026)

Gemini findings, checked one by one in a fresh clone at base `b8c8902` with the patch applied:

1. Slice before mapping: real. The first version ran `row.map(cell => cleanCell(cell))` and then sliced the extras off (`table-parser.ts:114-116`). Fixed: the row is now sliced to the header length first, then cleaned, then padded.
2. Padding test did not fail without the fix: real. The old test 2 (`| x |` alone) passed on unpatched code because cli-table3 pads a short row when no other row widened the table. Rewritten test 2 now has a wide row above the short row, and it fails without the fix. With the fix removed, 6 of the 7 new tests fail.
3. Empty-row test only tested trimming: real. The old input `|   |   |` splits to two cells already. Rewritten to `|   |`, which splits to one empty cell, with a wide row above it so the padding shows. It fails without the fix.
4. Missing edge coverage: real, added. Multiple missing cells (test 2, two cells short), multiple extra cells (new test, three extra cells), and a very wide ignored cell (new test, 60 x's, string absent from output, every line at most 80 characters). All three fail without the fix.
5. Incomplete test gate: real in part. The earlier `pnpm test:all` run did fail before knip, audit, and semgrep, and `dist/cli.js` was never built then. This round `pnpm run build` passes and writes `dist/cli.js`. The full gate was not re-run this round; the 31 pre-existing AVA failures are from the earlier run and its clean-tree control.
6. PR body had AI-agent tells: real. Rewritten plainly, with specific facts and numbers, no em dashes.
7. Changeset and body disagreed: real. The changeset said "merging cells" while the body said the last cell spans the extra columns. A live probe of the unpatched code settles it: the short row renders as one wide empty cell across the B column and the extra column, with no divider between them. "Span" is the accurate word. The changeset now says "stretching the last cell across the extra columns".

Latent, delimiter row: real and pre-existing, left alone. The parser checks the separator row only with `separatorRow?.every(cell => /^:?-+:?$/.test(cell))` (`table-parser.ts:64-67`). It never compares the separator cell count to the header count. A live probe shows a 3-column header with a 2-cell separator still renders a table, and a 2-column header with a 3-cell separator also renders one. That is outside #2664, which is about data rows, so this fix does not change it.

## Notes for submission

- The claim comment on #2664 is being posted by a separate browser task. Confirm it is live before opening the PR. Memory now records that maintainer akramcodez assigned #2664 to Ryan on Dec 8, 2026 after Ryan claimed it.
- Do NOT Gemini-verify this patch yet in this build step; the browser submission task runs Gemini verification on the exact final patch in a new chat before submitting, per the auto-submit gate. The patch file above is the exact final patch.
- Environment notes: the first `pnpm test:all` run was lost to a runtime restart (0-byte log, no result); the global pnpm install was wiped by the same restart and was reinstalled (11.0.9). The rerun completed and is saved in `gate.log`. The clone's `.git/config` was sanitized by the runtime (`config.untrusted.*`); git still works.
- Logs in this directory: `gate.log` (full gate output), `clean-tree-control.log` (clean-tree run of the 9 failing spec files).
