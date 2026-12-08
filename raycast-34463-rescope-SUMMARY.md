# raycast/extensions #34463 — RESCOPE after TurboCoder13 review (Dec 8, 2026)

## Reviewer feedback (verified live, all real)

TurboCoder13, CHANGES_REQUESTED review id 6249949752, Dec 8, 2026, 13:36:09 PT
(https://github.com/raycast/extensions/pull/34463#pullrequestreview-6249949752).
Comment id 7532114250, 13:40:31 PT: happy to approve once the points are addressed.
His review states it was drafted by Claude (Fable 5.2) on his behalf from a local
checkout at `07243e5`, with the test suite and a small execFile probe run on macOS.

Verified against the code at base `ae299371`, each claim checked, none taken on trust:

1. **The PR does not fix #31939. REAL.** `getBatteryData` (`Power/PowerUtils.ts:57`)
   uses only `execf` (ioreg, pmset `-g batt`, system_profiler). It never calls
   `getTimeOnBattery`. The only `execTail` caller is `getTimeOnBattery`
   (`PowerUtils.ts:100`, `pmset -g log`), called only from `PowerMonitor.tsx:103`
   (the Power tab) via `usePromise`. The menubar snapshot
   (`menubar/collect-snapshot.ts:105`) calls `getBatteryData`, not
   `getTimeOnBattery`. So this PR stops the Power tab's "time on battery" field
   loading forever. "Fixes #31939" would close an issue it does not touch.
2. **The hang exists in `execf`. REAL.** Node probe on this VM (Node v24.22.1,
   `execFile` with 1s timeout): a child ignoring SIGTERM never settles
   (no settle after 4s); a grandchild holding stdout rejects after ~1s, so
   `execf` already handles that case. `execf` backs most menubar collectors
   (cpu, storage, memory, network, battery, temperature all read through it).
   Path (a) is built as a separate draft in `builds/raycast-31939-execf/`.
3. **Timer overlap. REAL.** `spawn`'s `timeout` + `killSignal`, `timeoutTimer`
   and `failSafeTimer` overlapped: the spawn timeout and the timeout timer both
   killed at `timeoutMs`, and only the fail-safe timer rejected. Replaced with
   one timer that kills, destroys stdout and rejects at `timeoutMs`. The
   grandchild test now settles in ~1s instead of ~6s.
4. **Stale comment above the timers. REAL.** It described the earlier
   compile/lint fixes, not behavior. Removed.
5. **Changelog entry. REAL.** It had no blank line after the heading or before
   the next entry, named `execTail`, and described the menubar. Rewritten for
   what the user sees on the Power tab.
6. **Needs a run in Raycast on macOS before it leaves draft. OPEN GAP.**
   No macOS machine and no Raycast run is possible on this Linux VM. Not
   claimed. The PR stays a draft and the checklist item stays unticked.

Greptile threads on the PR (Dec 5) were already addressed at head `07243e5`:
the grandchild test kills the leaked `sleep` via a PID file in `finally`, and
the timer declarations compile (initialized at declaration).

## The rescope (path b, decided by parent)

- Drop "Fixes #31939" from the title and body.
- Retitle the PR for the Power tab.
- `exec.ts`: single settle timer (kill SIGKILL + destroy stdout + reject at
  `timeoutMs`), spawn `timeout` option removed, stale comment removed,
  docstring updated. A later fix round removed the dead `timedOut` branch
  in the close handler (the timer rejects first, so the branch could never
  do anything) and softened the docstring from "Always settles" to
  "Settles at the timeout".
- `exec-tail.test.ts`: 7 tests. The grandchild test uses a unique temp dir
  and passes the PID file as an argv element instead of mutating the
  environment. Timeouts are 3000ms, since Node takes 0.5-1.1s to start on
  this VM and a 1000ms timeout could fire before the child even starts.
  New tests: orphaned grandchild holding stdout, large output (1000 lines,
  tail 5), single 200KB line whole, non-zero exit after printing lines.
- `CHANGELOG.md`: blank lines fixed, entry rewritten for the Power tab,
  no `execTail` mention, no #31939 reference.

## Proposed PR title (new)

```
[System Monitor] Stop the Power tab time-on-battery field loading forever
```

## Proposed PR body (exact text)

```
The Power tab's time-on-battery field loads forever when the pmset log read stalls. execTail only settled when the child process closed, and its timeout kill used SIGTERM, which a child can ignore. It also waited for stdio to drain, so a child holding stdout open (or a grandchild holding it) blocked it too. The only caller is the pmset -g log read behind getTimeOnBattery, so a stalled pmset now fails the field instead of hanging it.

The timeout kill now uses SIGKILL, which a child cannot ignore. It also closes stdout and rejects with a timeout error if the child has not closed by then. The rejection happens at the timeout even if a grandchild holds stdout open, so the field fails instead of hanging.

This does not fix #31939. The menubar never calls execTail; its battery collector uses execf only. A separate PR fixes execf for #31939.

Tested on a Linux VM only. Not tested on macOS, and a stalled pmset -g log was not reproduced on macOS.

## Screencast

<!-- If you add a new extension or command, include a screencast (or screenshot for straightforward changes). A good screencast will make the review much faster - especially if your extension requires registration in other services. -->

## Checklist

- [ ] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [ ] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [ ] I ran `npm run build` and tested this distribution build in Raycast (not tested in Raycast itself, Linux VM only)
- [ ] I checked that files in the `assets` folder are used by the extension itself
- [ ] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
```

## Diff summary

- Patch: `raycast-34463-rescope.patch` (232 lines), full diff vs base
  `ae299371`, 3 files, +176/-7.
- `extensions/system-monitor/src/lib/exec.ts` — single settle timer, spawn
  timeout option removed, stale comment removed, dead `timedOut` branch
  removed.
- `extensions/system-monitor/src/__tests__/exec-tail.test.ts` — 7 tests
  (new file vs base): never-exits, grandchild holds stdout, orphaned
  grandchild holds stdout, large output, single long line, well-behaved,
  non-zero exit after printing lines.
- `extensions/system-monitor/CHANGELOG.md` — entry rewritten for the Power tab.
- Base commit: `ae299371`. PR head before rescope: `07243e5` on branch
  `patch-2` in TheAgencyMGE/extensions.
- Do NOT push to the PR branch yet. Parent handles submit after Gemini
  re-verification.

## Test evidence (all read back)

Worktree: `~/workspace/claude-oss-100/.scratch/raycast-34463-head/`
(node_modules symlinked from the main scratch clone).

1. **`npx vitest run src/__tests__/exec-tail.test.ts` — PASS, 7/7.**
   Never-exits child rejects in 3106ms; grandchild-holds-stdout rejects in
   3078ms; orphaned grandchild rejects in 3024ms (all at the 3000ms
   timeout); large output returns the last 5 of 1000 lines; single 200KB
   line returns whole; well-behaved command resolves with tailed output;
   non-zero exit after printing lines rejects with "exited with code 3".
   No `sleep` processes leaked after the run.
2. **`npm test` (full suite) — PASS: 109 passed, 1 skipped, 24 files
   passed, 1 skipped.** (106 before this round + 3 new tests.)
3. **`npm run lint` (`ray lint`) — PASS** (ESLint + Prettier).
4. **`npx tsc --noEmit`** — 8 errors, all `ExtensionPreferences` /
   `Preferences` namespace errors in files this change does not touch
   (PowerMonitor, menubar-system-monitor, system-monitor, plus Cpu/Disk/
   Memory monitors on base). Output is byte-identical to pristine base
   `ae299371` (verified in a fresh worktree at the base commit): all
   pre-existing, caused by missing Raycast API type generation on this
   Linux VM. Zero new errors.
5. **Patch verification** — `git apply --check` clean on a fresh worktree
   at base `ae299371`; applied result is byte-identical to the worktree
   for all three files.
6. **`npm run build` — DOES NOT RUN on this VM.** The prebuild step needs
   `clang` (macOS toolchain), which is not installed. The checklist no
   longer claims a `ray build` run.
7. **NOT RUN / NOT VERIFIABLE HERE:** the Power tab on macOS with a real
   stalled `pmset -g log`, and a run in Raycast itself. Flagged honestly,
   not claimed.

## AI-writing-ban sweep (title and body)

Checked by hand. No em dashes. None of the banned words appear. No "Not
just X but also Y" parallelisms. No rule-of-three adjective stacks. No Title
Case headings. No inline-header bullet lists. No chat filler.

## Gemini fix round (Dec 8, 2026) — FAIL chat https://gemini.google.com/app/67daadb3adda3144

Every finding checked against the files or by probe before fixing.

- (a) "Always settles is false, orphaned grandchild keeps the promise
  hanging." WRONG. The settle timer calls settleReject directly, so the
  promise settles at the timeout regardless of the pipe. Proven by the
  test suite itself: the grandchild test settles in 3078ms and the
  orphaned-grandchild test in 3024ms, both at the 3000ms timeout. Code
  kept; body wording changed from "always settles" to what the tests
  prove (rejection at the timeout even with a grandchild holding stdout).
- (b) `timedOut` branch in the close handler effectively dead. REAL. The
  timer rejects first, so by the time close fires the settled guard makes
  the branch a no-op. Removed, with the `timedOut` variable.
- (c) SIGTERM test name misleading. REAL. The timer kills with SIGKILL,
  so the test proves the timer path. Renamed to "rejects at the timeout
  when the child never exits".
- (d) Grandchild test env mutation + PID-file cleanup fragile. REAL.
  Rewritten: unique temp dir per test via mkdtemp, PID file passed as an
  argv element (`process.argv[1]`), no environment mutation, cleanup in
  `finally`.
- (e) Well-behaved test lacks a large-output case. REAL. Added: 1000
  lines with tail 5, and a single 200KB line returned whole.
- (f) Non-zero-exit test only checks the message. REAL, cheap fix.
  Strengthened: child prints a line then exits 3, test asserts rejection
  with the code and a settle bound.
- (g) Body claims macOS/pmset behavior not reproduced on macOS. REAL.
  Body now says plainly: tested on a Linux VM only, not tested on macOS,
  stalled pmset not reproduced on macOS. The `ray build` claim was also
  removed: `npm run build` cannot run here (prebuild needs clang).
- (h) AI-writing signs in the body. REAL. Body rewritten plain and short:
  no "always settles", no "single timer" phrasing, no formulaic scope
  note.

Also found while probing: Node takes 0.5-1.1s to start on this VM, and in
one probe a 1000ms timeout fired before the child even ran its first line.
That is why the timeout tests now use 3000ms. An earlier probe that showed
execFile settling at ~1.1s under SIGTERM was the same artifact: the
timeout's SIGTERM arrived before the child installed its handler.
