# ccmux #269 draft - status: BUILT, patch ready, not submitted

Issue: https://github.com/epilande/ccmux/issues/269
Title: Show tmux window indices and sort sidebar rows numerically
Repo: epilande/ccmux, base branch main, HEAD f5d45f8
Scratch clone: ~/workspace/claude-oss-100/.scratch/ccmux-269
Patch: ~/workspace/claude-oss-100/builds/ccmux-269/ccmux-269.patch (10 files, +419/-13)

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
  target (`dev:2.0` gives 2) and returns null when there is none. Only
  plain decimal digits count: a `/^\d+$/` check rejects `dev:.0`
  (Number("") is 0), `dev:0x1.0`, and `dev:1e2.0`. `groupSessions` sorts
  members numerically by that index inside tmux session groups only, stable,
  with unparseable targets keeping their prior order at the end. Project and
  directory grouping keep their prior order. While searching, members keep
  their relevance order instead of being re-sorted. The needs attention band
  sorts by waiting time first (longest waiting first), with the window index
  only breaking ties. Search group ranking is untouched: `sortGroups`
  still orders groups by best member score.
- src/lib/preferences.ts: `window` added to COLUMN_FIELDS, so it is a
  normal column field users can place in `columns` or `sidebar.columns`.
- src/tui/components/session-columns.ts: the window field has a fixed
  width of 2, the column label `window`, a `hasFieldData` case that is
  true only when the target has a numeric window, and a place in
  SIDEBAR_DEFAULT_COLUMNS row 1 left after `index`. New `windowColumnWidth`
  and `sizeWindowColumn` helpers pin the column to one width for the whole
  list: 2 columns while every index is below 100, 3 once a 3-digit index
  shows up, so window 100 never reads as 10.
- src/tui/components/SessionItem.tsx: a `window` case in the cell switch
  renders the parsed index, blank when there is none. `visibleField`
  hides the cell on rows with no window index, so paneless rows do not
  reserve the 2 columns.
- src/tui/components/SessionList.tsx: computes the list-wide window width
  from the rows on screen and applies it through `sizeWindowColumn`, in
  both the sidebar and the full-screen list.
- README.md: the sidebar defaults line now lists
  `index, window, status, project`.
- Tests: grouping.test.ts gains `tmuxWindowIndex` edge-case tests
  (window 0, malformed targets), band FIFO and tiebreak tests, a project
  grouping order test, a same-window multi-pane tie test, a multi-null
  band ordering test, and a search relevance test. session-columns.test.ts
  gains `windowColumnWidth` and `sizeWindowColumn` tests and a window
  `hasFieldData` case. SessionItem.test.tsx gains a sidebar render test
  showing the window index in its own column.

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
also shrank by the same 3 columns, so a 17-character prompt no longer
fits on row 2 at 30 columns. The PR body states both tradeoffs in
plain words so the maintainer can judge them.

## Proposed PR title

fix(tui): show tmux window index and sort sidebar rows numerically

## Proposed PR body

Sidebar rows grouped by tmux session now show the tmux window index and order by it numerically, so window 2 lists before window 10. The change covers each session group. A waiting window keeps its waiting marker in the band and returns to its numeric spot in its home group when the wait clears.

Members of a tmux session group sort by the window index parsed from the tmux target, and sessions with no window index keep their prior order at the end. The sidebar row shows the window index in a new window column after the quick-jump number. The window field is a normal column field, so sidebar.columns can move or drop it. The README sidebar defaults line now lists the window column.

Two things stay as they were. The needs attention band still orders by waiting time, longest waiting first; the window index only breaks ties. While searching, rows inside a group keep their relevance order, and groups still rank by best match.

The column is 2 wide while every index is below 100 and 3 wide once a 3-digit index shows up, so window 100 never reads as 10.

One tradeoff at a 30-column rail: the new column takes 2 columns plus a gap, so a worktree row there truncates its branch to the first letter, alpha/wt:f…+ instead of alpha/wt:fix+. The repo, worktree name, PR number, and agent still show. The rows-redesign test now asserts the truncated form at 30 columns and the full form at wider rails. The same 3 columns also shrink the row-2 prompt budget, so the sidebar prompt test now uses a shorter prompt; a 17-character prompt no longer fits on row 2 at 30 columns.

Closes #269

## Test evidence

- `bun test src/tui/utils/grouping.test.ts src/tui/components/session-columns.test.ts src/tui/components/SessionItem.test.tsx src/tui/components/SessionList.test.tsx src/tui/components/rows-redesign.test.tsx`: 521 pass, 0 fail, 13063 expect() calls.
- `bun test` on the other files that import the changed modules (GroupHeader, GroupPreview, SessionItem.summary, prompt-block): 80 pass, 0 fail.
- `bun run typecheck` (`tsc --noEmit`): exit 0, no output.
- `git apply --check` of the patch against HEAD f5d45f8: clean.
- Live render (Dec 8, 2026): an isolated tmux server with a stand-in
  `claude` agent pane and an isolated daemon (port 2270) showed the
  sidebar row as ` 1 1 ● ~ ... cc`: quick-jump 1, window 1, status dot,
  project, agent code. The window column renders live with the real
  index in its own cell.
- Full suite: attempted Dec 8, 2026 and killed partway (1809 pass, 33
  fail at the kill point). Every failure was a 5-second timeout in
  worktree, spawn, or sidebar-tmux integration tests, none in any file
  this patch touches, while sibling agents ran full suites on the same
  machine. The Dec 6 baseline full run was 7105 pass, 13 fail, 4 skip
  out of 7122 tests, with the 13 failures in daemon git and gh worktree
  tests that fail the same way on clean HEAD. This patch adds 12 tests
  on top of the targeted files, all passing.
- `bun install` was run once inside the scratch clone so the tests could run (node_modules was absent). It is git-ignored and not part of the patch.
- Fix round (Dec 8, 2026): a first Gemini review failed on the real
  patch (chat https://gemini.google.com/app/a706683b13bb40cd). All nine
  findings were checked against the files: the parser coercion bug, the
  global sort leak, the search relevance break, the band FIFO break,
  the undisclosed prompt shortening, the 3-digit clipping, and the
  test gaps were real and are fixed in this patch. The 30-column
  truncation was already disclosed in the body and stays disclosed.
  The patch needs a fresh Gemini review before submit.

## Files changed

- README.md
- src/lib/preferences.ts
- src/tui/components/SessionItem.test.tsx
- src/tui/components/SessionItem.tsx
- src/tui/components/SessionList.tsx
- src/tui/components/rows-redesign.test.tsx
- src/tui/components/session-columns.test.ts
- src/tui/components/session-columns.ts
- src/tui/utils/grouping.test.ts
- src/tui/utils/grouping.ts

10 files, 419 insertions, 13 deletions. Nothing was submitted, claimed, pushed, commented, or opened as a PR.
