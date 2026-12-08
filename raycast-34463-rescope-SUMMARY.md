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
  docstring updated.
- `exec-tail.test.ts`: grandchild timing bound tightened 10000ms to 5000ms
  and test timeout 15000ms to 10000ms, since it now settles at the timeout.
- `CHANGELOG.md`: blank lines fixed, entry rewritten for the Power tab,
  no `execTail` mention, no #31939 reference.

## Proposed PR title (new)

```
[System Monitor] Stop the Power tab time-on-battery field loading forever
```

## Proposed PR body (exact text)

```
The Power tab's time-on-battery field loads forever when the pmset log read stalls: execTail only settled on the child process close event, and its timeout kill used SIGTERM, which a child can ignore. It also waited for stdio to drain, so a child holding stdout open (or via a grandchild) blocked it too. The only caller is the pmset -g log read behind getTimeOnBattery, so a stalled pmset now fails the field instead of hanging it.

This makes execTail always settle: a single timer kills the child with SIGKILL, which cannot be ignored, closes stdout, and rejects with a timeout error if the child has not closed by the timeout.

Scope note: this PR does not fix #31939. The menubar never calls execTail; its battery collector uses execf only. A separate PR gives execf the same guarantee for #31939.

## Screencast

<!-- If you add a new extension or command, include a screencast (or screenshot for straightforward changes). A good screencast will make the review much faster - especially if your extension requires registration in other services. -->

## Checklist

- [ ] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [ ] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [ ] I ran `npm run build` and tested this distribution build in Raycast (not tested in Raycast itself here, Linux VM only; verified by `ray build` plus the unit tests below)
- [ ] I checked that files in the `assets` folder are used by the extension itself
- [ ] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
```

## Diff summary

- Patch: `raycast-34463-rescope.patch` (186 lines), full diff vs base
  `ae299371`, 3 files, +130/-7.
- `extensions/system-monitor/src/lib/exec.ts` — single settle timer, spawn
  timeout option removed, stale comment removed.
- `extensions/system-monitor/src/__tests__/exec-tail.test.ts` — grandchild
  timing bound tightened.
- `extensions/system-monitor/CHANGELOG.md` — entry rewritten for the Power tab.
- Base commit: `ae299371`. PR head before rescope: `07243e5` on branch
  `patch-2` in TheAgencyMGE/extensions.
- Do NOT push to the PR branch yet. Parent handles submit after Gemini
  re-verification.

## Test evidence (all read back)

Worktree: `~/workspace/claude-oss-100/.scratch/raycast-34463-head/`
(node_modules symlinked from the main scratch clone).

1. **`npx vitest run src/__tests__/exec-tail.test.ts` — PASS, 4/4.**
   SIGTERM-ignoring child rejects in 1073ms; grandchild-holds-stdout rejects
   in 1022ms (was ~6s before the single-timer change); well-behaved command
   resolves with tailed output; non-zero exit rejects.
2. **`npm test` (full suite) — PASS: 106 passed, 1 skipped, 24 files
   passed, 1 skipped.** Same counts as the Dec 5 run.
3. **`npm run lint` (`ray lint`) — PASS** (ESLint + Prettier).
4. **`npx tsc --noEmit`** — 8 errors, all `ExtensionPreferences` /
   `Preferences` namespace errors in files this change does not touch
   (PowerMonitor, menubar-system-monitor, system-monitor, plus Cpu/Disk/
   Memory monitors on base). Output is byte-identical to pristine base
   `ae299371`: all pre-existing, caused by missing Raycast API type
   generation on this Linux VM. Zero new errors.
5. **Patch verification** — `git apply --check` clean on a fresh worktree
   at base `ae299371`; applied result is byte-identical to the worktree
   for all three files.
6. **NOT RUN / NOT VERIFIABLE HERE:** the Power tab on macOS with a real
   stalled `pmset -g log`, and a run in Raycast itself. Flagged honestly,
   not claimed.

## AI-writing-ban sweep (title and body)

Checked by hand. No em dashes. None of the banned words appear. No "Not
just X but also Y" parallelisms. No rule-of-three adjective stacks. No Title
Case headings. No inline-header bullet lists. No chat filler.
