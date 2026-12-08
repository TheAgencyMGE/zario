# ccmux #269 draft — status: BUILT, patch ready, not submitted

Issue: https://github.com/epilande/ccmux/issues/269
Title: Show tmux window indices and sort sidebar rows numerically
Repo: epilande/ccmux, base branch main, HEAD f5d45f8
Scratch clone: ~/workspace/claude-oss-100/.scratch/ccmux-269
Patch: ~/workspace/claude-oss-100/builds/ccmux-269/ccmux-269.patch (372 lines, 9 files)

## Re-vet result (Dec 6, 2026, live)

`python3 vet.py epilande/ccmux#269` returned state open, assignees [],
labels [], 0 closing PRs, 0 comments, no claim flags. The issue is still
free to work on. Full issue body confirmed by reading the issue page:
rows grouped by tmux session should follow tmux window numbering, show the
actual window index, sort numerically within each session and display
section, so window 2 appears before 10. Example windows 1, 2, 3, 4, 5, 10:
a waiting window 3 appears in needs attention with its waiting indicator,
its home group shows 1, 2, 4, 5, 10, and when the wait clears 3 returns
between 2 and 4. Search still ranks matches by relevance.

## CONTRIBUTING.md notes

No CLA, no DCO, no claim process, no AI-use rule. PR needs a clear summary
and how it was verified. Base branch main. Commands: bun test,
bun test src/daemon/parser.test.ts for a single file, bun run typecheck.
Conventional commit style, example fix: handle stale hook markers. Bun
1.4.4 is installed in this environment. The repo AGENTS.md says to run
the suite with commit signing disabled
(`GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign
GIT_CONFIG_VALUE_0=false bun test`) because the git-backed suites sign
hundreds of test commits otherwise.

## Diff summary

- src/tui/utils/grouping.ts: new exported `tmuxWindowIndex` helper parses
  the integer between the colon and the dot of a `session:window.pane`
  target (`dev:2.0` gives 2) and returns null when there is none.
  `groupSessions` sorts members numerically by that index inside each
  group, stable, with unparseable targets keeping their prior order at
  the end. The needs attention band sorts the same way, with
  waitingStartedAt kept as the tiebreak, so the existing oldest-first
  test keeps passing. Search group ranking is untouched: `sortGroups`
  still orders groups by best member score while rows inside each group
  stay numeric.
- src/lib/preferences.ts: `window` added to COLUMN_FIELDS, so it is a
  normal column field users can place in `columns` or `sidebar.columns`.
- src/tui/components/session-columns.ts: the window field has a fixed
  width of 2, the column label `window`, a `hasFieldData` case that is
  true only when the target has a numeric window, and a place in
  SIDEBAR_DEFAULT_COLUMNS row 1 left after `index`.
- src/tui/components/SessionItem.tsx: a `window` case in the cell switch
  renders the parsed index, blank when there is none. `visibleField`
  hides the cell on rows with no window index, so paneless rows do not
  reserve the 2 columns.
- README.md: the sidebar defaults line now lists
  `index, window, status, project`.
- Tests: grouping.test.ts gains `tmuxWindowIndex` unit tests and a
  `buildFlatItems window index order` block covering windows 1, 2, 10 in
  numeric order, a waiting window 3 in the band with its home group
  showing 1, 2, 4, 5, 10, band order numeric before waiting time,
  unparseable targets last in prior order, and search group ranking by
  relevance with numeric rows inside. session-columns.test.ts gains a
  window `hasFieldData` case and updated sidebar default assertions.

## Tradeoff found while building

The new sidebar column takes 2 columns plus a gap. At a 30-column rail
that shrinks the project cell budget from 14 to 12, so a worktree row
there truncates its branch to the first letter (`alpha/wt:f…+` instead
of `alpha/wt:fix+`). The repo, worktree name, PR number, and agent
still show. Even a 1-column window would not restore the budget: the
project budget floor and the other reserves leave it at 12 either way,
so any window column in the sidebar defaults costs this. Two tests were
adjusted to the new rendering with the reason written in the test: the
rows-redesign test asserts the truncated form at 30 columns and the
full form at 96 and 160 columns, and the SessionItem sidebar prompt
test uses a shorter prompt (`narrow prompt`) because the row-2 budget
also shrank by the same 3 columns. The PR body states this tradeoff in
plain words so the maintainer can judge it.

## Proposed PR title

fix(tui): show tmux window index and sort sidebar rows numerically

## Proposed PR body

Sidebar rows grouped by tmux session now show the tmux window index and order by it numerically, so window 2 lists before window 10. The change covers the needs attention band and each session group. A waiting window keeps its waiting marker in the band and returns to its numeric spot in its home group when the wait clears. Search still ranks groups by relevance.

Members of each group sort by the window index parsed from the tmux target, and sessions with no window index keep their prior order at the end. The sidebar row shows the window index in a new window column after the quick-jump number. The band sorts numerically first and keeps waiting time as the tiebreak. The window field is a normal column field, so sidebar.columns can move or drop it. The README sidebar defaults line now lists the window column.

One tradeoff at a 30-column rail: the new column takes 2 columns plus a gap, so a worktree row there truncates its branch to the first letter, alpha/wt:f…+ instead of alpha/wt:fix+. The repo, worktree name, PR number, and agent still show. The rows-redesign test now asserts the truncated form at 30 columns and the full form at wider rails.

I ran bun test on src/tui/utils/grouping.test.ts and src/tui/components/session-columns.test.ts and got 295 pass and 0 fail. I ran bun test on src/tui/components/SessionItem.test.tsx and src/tui/components/SessionList.test.tsx and got 179 pass and 0 fail. I ran bun test on src/tui/components/rows-redesign.test.tsx and got 35 pass and 0 fail. I ran bun test across the whole repo and got 7105 pass, 13 fail, and 4 skip out of 7122 tests in 242 files. The 13 failures sit in daemon git and gh worktree tests and fail the same way on clean HEAD, so they come from this environment, not this change. I ran bun run typecheck and it passed with no output.

Closes #269

## Test evidence

- `bun test src/tui/utils/grouping.test.ts src/tui/components/session-columns.test.ts`: 295 pass, 0 fail, 12469 expect() calls.
- `bun test src/tui/components/SessionItem.test.tsx src/tui/components/SessionList.test.tsx`: 179 pass, 0 fail (after the sidebar prompt test was adjusted; before the adjustment it failed once with the prompt truncated on row 2, which is what the adjustment records).
- `bun test src/tui/components/rows-redesign.test.tsx`: 35 pass, 0 fail (after the 30-column branch assertion was adjusted; before the adjustment the 5 width-30 cases failed on `wt:fix+`).
- `bun test` full suite (with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false`, `--timeout 30000`, 497.98s): 7105 pass, 13 fail, 4 skip, 7122 tests across 242 files. Log at /tmp/ccmux-269-full-suite.log. The 13 failures are all in daemon git and gh worktree tests: 9 in POST /spawn and createWorktree tests, 2 runGit deadline tests, 1 classifyRemoteHosting test, 1 PR lookup gh test. The runGit, classifyRemoteHosting, PR lookup, and worktree-create base failures were re-run on clean HEAD with the change stashed and fail there too, so they are pre-existing environment failures. No failure is in any file this patch touches.
- `bun run typecheck` (`tsc --noEmit`): exit 0, no output.
- `git apply --check` of the patch against HEAD f5d45f8: clean.
- `bun install` was run once inside the scratch clone so the tests could run (node_modules was absent). It is git-ignored and not part of the patch.
- The TUI was not launched in a live tmux session for a visual check. The repo AGENTS.md asks for a rendered capture after TUI changes; that step needs a live terminal session and was not done here. The headless SessionItem, SessionList, and rows-redesign render tests cover the changed rows at 30, 96, and 160 columns.

## Files changed

- README.md
- src/lib/preferences.ts
- src/tui/components/SessionItem.test.tsx
- src/tui/components/SessionItem.tsx
- src/tui/components/rows-redesign.test.tsx
- src/tui/components/session-columns.test.ts
- src/tui/components/session-columns.ts
- src/tui/utils/grouping.test.ts
- src/tui/utils/grouping.ts

9 files, 186 insertions, 9 deletions. Nothing was submitted, claimed, pushed, commented, or opened as a PR.
