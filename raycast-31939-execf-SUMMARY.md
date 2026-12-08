# raycast/extensions #31939 — NEW draft PR via execf (Dec 8, 2026)

Path (a) from TurboCoder13's review on PR #34463 (review id 6249949752,
Dec 8, 2026). The menubar spinner in #31939 is caused by a never-settling
read in `execf`, not `execTail`. This draft fixes `execf` directly and
closes #31939. PR #34463 was rescoped to the Power tab instead
(see `builds/raycast-34463-rescope/`).

## Vetting evidence

- Issue: https://github.com/raycast/extensions/issues/31939 — "[System Monitor]
  No information available - stuck", opened Oct 5, 2026 by @cpmaddockman,
  labels `bug`, `extension`, `extension: raycast-system-monitor`,
  `platform: macOS`. State open, no assignees, no claim. Re-checked live
  Dec 4, 2026 (see `builds/raycast-31939/SUMMARY.md`); no closing PR has
  appeared since. Parent must live re-vet immediately before submit.
- Repo rules (CONTRIBUTING.md + PR template, read in full Dec 4): no CLA,
  no DCO, no AI-use disclosure rule, no claim requirement, base branch
  `main`, tests `npm test` (`vitest run`), `npm run lint` (`ray lint`).

## Cause, verified in the code and by probe

The menubar command shows the spinner while `usePromise(loadMenuBarSnapshot)`
is pending. `collectMenuBarSnapshot` runs all collectors under `Promise.all`,
each wrapped in `collectValue`'s try/catch, so a collector that throws or
rejects shows as failed, not a spinner. The spinner can only persist if a
collector's promise never settles. Every menubar collector
(cpu, storage, memory, network, battery, temperature) reads through `execf`
(`src/lib/exec.ts`), which is promisified `execFile` with a 30s timeout and
the default SIGTERM kill.

Node probe on this VM (Node v24.22.1, `execFile` with 1s timeout, run Dec 8):
- Child ignoring SIGTERM: promise NEVER settles (no settle after 4s).
- Grandchild holding stdout: rejects after ~1s, so `execf` already handles
  that case.
- Same SIGTERM-ignoring child with `killSignal: "SIGKILL"`: rejects after
  ~1.1s.

So a helper command that ignores SIGTERM wedges the whole menubar snapshot.
The alternative TurboCoder13 named, a deadline in `collectValue`
(`src/menubar/collect-snapshot.ts`), would also bound the wait, but the
SIGKILL change is one line, matches what `execTail` already does, and
fixes the hang at the source for every caller, not just the menubar.

Scope honesty: the issue gives no repro beyond "toggle the menubar", and the
code is already heavily hardened, so no single line can be proven to be the
reporter's exact cause. This fix removes a demonstrated never-settles path
in the exact code that drives the spinner, proven by a regression test that
hangs on the old code.

## The fix (execf always settles, 3 files, +80/-3)

- `src/lib/exec.ts` — `execf`: timeout kill now uses `killSignal: "SIGKILL"`,
  which cannot be ignored. New optional 4th parameter `timeoutMs`
  (default 30s) so tests can use a short timeout; existing callers are
  unchanged.
- `src/__tests__/execf-timeout.test.ts` (new, 3 vitest tests):
  - Rejects promptly when the child ignores SIGTERM (the regression test).
  - Rejects promptly when the child exits but a grandchild holds stdout open.
  - Still resolves with stdout for a well-behaved command.
  - The grandchild test kills the leaked `sleep` via a PID file in `finally`,
    same pattern as the exec-tail test.
- `CHANGELOG.md` — "Stop the Menubar Spinning Forever When a Command Stalls"
  entry with `{PR_MERGE_DATE}` and a user-facing description.

## Proposed PR title

```
[System Monitor] Stop the menubar spinning forever when a command stalls
```

## Proposed PR body (exact text)

```
Fixes #31939.

The menubar kept spinning because a stalled helper command could leave the snapshot collection hanging forever: execf uses execFile with a 30s timeout, but the timeout kill sends SIGTERM, which a child can ignore. When the child ignores it, the promise never settles, and since the menubar awaits all collectors in Promise.all, one never-settling read wedges the whole menu. Every menubar collector reads through execf.

This gives execf the same guarantee execTail already has: the timeout kill now uses SIGKILL, which cannot be ignored, so a stalled command rejects after the timeout instead of hanging. execf also takes an optional timeoutMs so tests can use a short timeout; existing callers are unchanged.

Scope note: the report gives no repro beyond toggling the menubar, so this removes a demonstrated never-settles path in the exact code that drives the spinner rather than claiming a proven reproduction of the reporter's machine.

## Screencast

<!-- If you add a new extension or command, include a screencast (or screenshot for straightforward changes). A good screencast will make the review much faster - especially if your extension requires registration in other services. -->

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [ ] I ran `npm run build` and tested this distribution build in Raycast (not tested in Raycast itself here, Linux VM only; verified by `ray build` plus the unit tests below)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
```

## Diff summary

- Patch: `raycast-31939-execf.patch` (110 lines), `git diff` vs base
  `ae299371`, 3 files, +80/-3.
- Base commit: `ae299371`. Branch name for submit: `fix/execf-sigkill-timeout`.
- No CLA, no DCO, no claim required. DCO sign-off not needed for this repo.
- Do NOT push or open the PR yet. Parent handles submit after Gemini
  verification and live re-vet.

## Test evidence (all read back)

Worktree: `~/workspace/claude-oss-100/.scratch/raycast-31939-execf-work/`
(node_modules symlinked from the main scratch clone).

1. **Regression test fails on unfixed code (proven)** — with the `exec.ts`
   change stashed, the "ignores SIGTERM" test fails: the promise never
   settles and vitest kills the test at its 10s timeout (13.6s run,
   1 failed). Fix restored afterwards.
2. **`npx vitest run src/__tests__/execf-timeout.test.ts` — PASS, 3/3.**
   SIGTERM-ignoring child rejects in 1117ms; grandchild-holds-stdout
   rejects in 1105ms; well-behaved command resolves with stdout.
3. **`npm test` (full suite) — PASS: 105 passed, 1 skipped, 24 files
   passed, 1 skipped.** (103 pre-existing + 3 new; the rescope worktree
   shows 106 passed because it carries the 4 exec-tail tests instead.)
4. **`npm run lint` (`ray lint`) — PASS** (ESLint + Prettier).
5. **`npx tsc --noEmit`** — same 8 pre-existing `ExtensionPreferences` /
   `Preferences` errors as pristine base (missing Raycast API type
   generation on this Linux VM). Zero new errors.
6. **Patch verification** — `git apply --check` clean on a fresh worktree
   at base `ae299371`; applied result is byte-identical to the worktree
   for all three files.
7. **NOT RUN / NOT VERIFIABLE HERE:** the menubar on macOS Tahoe with a
   real stalled helper command, and a run in Raycast itself. Flagged
   honestly, not claimed.

## AI-writing-ban sweep (title and body)

Checked by hand. No em dashes. None of the banned words appear. No "Not
just X but also Y" parallelisms. No rule-of-three adjective stacks. No Title
Case headings. No inline-header bullet lists. No chat filler.
