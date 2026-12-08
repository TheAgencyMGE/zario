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
is pending (`menubar-system-monitor.tsx:36`). `collectMenuBarSnapshot` runs
all collectors under `Promise.all` (`collect-snapshot.ts:221`), each wrapped
in `collectValue`'s try/catch, so a collector that throws or rejects shows as
failed, not a spinner. The spinner can only persist if a collector's promise
never settles.

Five of the seven foreground collectors read through `execf`: memory
(`lib/memory-stats.ts`, sysctl and vm_stat), network (`NetworkUtils.ts:23`,
nettop), battery (`PowerUtils.ts:59-60,72`, ioreg, pmset, system_profiler),
storage (`lib/disk-info.ts:84`, df), os info (`lib/os-version.ts:13`,
sw_vers). Cpu is computed in process (`os.cpus()` in
`collect-snapshot.ts`). Temperature uses its own raw `execFile` call with a
5s timeout (`TemperatureUtils.ts:39`), not `execf`, and is not covered by
this change. The earlier claim that every collector reads through `execf`
was wrong; the PR body now states the split plainly.

Node probes on this VM (Node v24.22.1, run Dec 8, with a ready-marker
handshake so the child is proven running before the timeout fires):

- Child ignoring SIGTERM, old code (default SIGTERM kill, 3s timeout):
  callback at 30.7s with NO error. The read waits until the child exits on
  its own (the full 30s timeout, or never if it never exits) and then
  returns its output as a normal result.
- Same child, new code (killSignal SIGKILL, 3s timeout): callback at
  3.1s with signal SIGKILL. The read fails at the timeout.
- Grandchild holding stdout, old code: callback at 31.2s, no error.
- Grandchild holding stdout, new code: callback at 3.1s, signal SIGKILL.
  A grandchild holding stdout does NOT keep the callback from firing.

So a helper command that ignores SIGTERM wedges the menubar snapshot for
the full 30s (or forever, if it never exits). The earlier Dec 8 probe that
reported "never settles (no settle after 4s)" for the old code was right in
substance for a never-exiting child; the precise mechanism is that the read
waits on the child's exit and then resolves silently. An even earlier probe
that showed the old code settling at ~1.1s was a startup artifact: Node
takes 0.5-1.1s to start on this VM, and the timeout's SIGTERM arrived
before the child installed its handler.

The alternative TurboCoder13 named, a deadline in `collectValue`
(`src/menubar/collect-snapshot.ts`), would also bound the wait, but the
SIGKILL change is one line, matches what `execTail` already does, and
fixes the hang at the source for every caller, not just the menubar.

Scope honesty: the issue gives no repro beyond "toggle the menubar", and
no single line can be proven to be the reporter's exact cause. This fix
removes a demonstrated path where a stalled read wedges the snapshot,
proven by a regression test that fails on the old code.

## The fix (execf always settles, 3 files, +80/-3)

- `src/lib/exec.ts` — `execf`: timeout kill now uses `killSignal: "SIGKILL"`,
  which cannot be ignored. New optional 4th parameter `timeoutMs`
  (default 30s) so tests can use a short timeout; existing callers are
  unchanged. Docstring corrected to the probe-proven mechanism (old code
  waits on the child's exit and then returns its output as a normal
  result; it does not hang in every case, it waits out the timeout).
- `src/__tests__/execf-timeout.test.ts` (new, 3 vitest tests):
  - Rejects at the timeout when the child ignores SIGTERM (the regression
    test; fails on old code, see negative control below).
  - Rejects at the timeout when a grandchild holds stdout open.
  - Still resolves with stdout for a well-behaved command.
  - The grandchild test kills the leaked `sleep` via a PID file passed as
    an argv element (unique temp dir, no environment mutation).
- `CHANGELOG.md` — "Stop the Menubar Spinning Forever When a Command Stalls"
  entry with `{PR_MERGE_DATE}` and a user-facing description.

## Proposed PR title

```
[System Monitor] Stop the menubar spinning forever when a command stalls
```

## Proposed PR body (exact text)

```
Fixes #31939.

The menubar kept spinning when a helper command stalled. execf uses execFile with a 30s timeout, but the timeout kill sends SIGTERM, which a child can ignore. When the child ignores it, the read waits until the child exits on its own, up to the full 30s, and then returns its output as if nothing went wrong. If the child never exits, the read never settles, and since the menubar awaits all collectors in Promise.all, one stalled read wedges the whole menu.

Five of the seven snapshot collectors read through execf: memory (sysctl, vm_stat), network (nettop), battery (ioreg, pmset, system_profiler), storage (df), and os info (sw_vers). Cpu is computed in process. Temperature uses its own execFile call and is not covered here.

The timeout kill now uses SIGKILL, which cannot be ignored, so a stalled command fails the read at the timeout instead of waiting on the child. execf also takes an optional timeoutMs so tests can use a short timeout; existing callers are unchanged.

The report gives no repro beyond toggling the menubar. This removes a demonstrated path where a stalled read wedges the snapshot: a child that ignores SIGTERM now fails at the timeout instead of holding the read open.

## Screencast

<!-- If you add a new extension or command, include a screencast (or screenshot for straightforward changes). A good screencast will make the review much faster - especially if your extension requires registration in other services. -->

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [ ] I ran `npm run build` and tested this distribution build in Raycast (not tested in Raycast itself, Linux VM only)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)
```

## Diff summary

- Patch: `raycast-31939-execf.patch` (125 lines), `git diff` vs base
  `ae299371`, 3 files, +95/-3.
- Base commit: `ae299371`. Branch name for submit: `fix/execf-sigkill-timeout`.
- No CLA, no DCO, no claim required. DCO sign-off not needed for this repo.
- Do NOT push or open the PR yet. Parent handles submit after Gemini
  verification and live re-vet.

## Test evidence (all read back)

Worktree: `~/workspace/claude-oss-100/.scratch/raycast-31939-execf-work/`
(node_modules symlinked from the main scratch clone).

1. **Regression test fails on unfixed code (proven)** — with the `exec.ts`
   change stashed, the "ignores SIGTERM" test fails: the promise does not
   settle within the 15s vitest timeout (old code waits the full 30s
   timeout), and the grandchild test fails the same way. 2 failed,
   1 passed. Fix restored afterwards. The tests discriminate old vs new
   code.
2. **`npx vitest run src/__tests__/execf-timeout.test.ts` — PASS, 3/3.**
   SIGTERM-ignoring child rejects in 3199ms; grandchild-holds-stdout
   rejects in 3027ms; well-behaved command resolves with stdout. No
   `sleep` processes leaked after the run.
3. **`npm test` (full suite) — PASS: 105 passed, 1 skipped, 24 files
   passed, 1 skipped.** (103 pre-existing + 3 new; the rescope worktree
   shows 109 passed because it carries the 7 exec-tail tests instead.)
4. **`npm run lint` (`ray lint`) — PASS** (ESLint + Prettier).
5. **`npx tsc --noEmit`** — same 8 pre-existing `ExtensionPreferences` /
   `Preferences` errors as pristine base (missing Raycast API type
   generation on this Linux VM). Zero new errors. The base output was
   verified byte-identical in a fresh worktree at `ae299371`.
6. **Patch verification** — `git apply --check` clean on a fresh worktree
   at base `ae299371`; applied result is byte-identical to the worktree
   for all three files.
7. **NOT RUN / NOT VERIFIABLE HERE:** the menubar on macOS Tahoe with a
   real stalled helper command, and a run in Raycast itself. Flagged
   honestly, not claimed. `npm run build` does not run on this VM either
   (prebuild needs clang); the checklist no longer claims a `ray build`
   run.

## AI-writing-ban sweep (title and body)

Checked by hand. No em dashes. None of the banned words appear. No "Not
just X but also Y" parallelisms. No rule-of-three adjective stacks. No Title
Case headings. No inline-header bullet lists. No chat filler.

## Gemini fix round (Dec 8, 2026) — FAIL chat https://gemini.google.com/app/d061cdc19e03de8b

Every finding checked against the files or by probe before fixing.

- (a) "Even with SIGKILL a grandchild holding stdout keeps the callback
  from firing, so the promise never settles." WRONG. Clean probe with a
  ready-marker handshake (grandchild proven to exist before the timeout):
  old code settles at 31.2s with no error, new code settles at 3.1s with
  signal SIGKILL. The callback fires at the timeout even with a
  grandchild holding stdout. No code change needed beyond the SIGKILL
  already in the patch. But the probe corrected the mechanism in the body
  and docstring: the old code does not "never settle" in every case, it
  waits on the child's exit and then resolves silently.
- (b) Test hygiene (env mutation, PID-file cleanup, leaked sleep). REAL.
  Rewritten: unique temp dir per test via mkdtemp, PID file passed as an
  argv element, no environment mutation, cleanup in `finally`. The
  earlier probe that showed ~1.1s settles under old code was a startup
  artifact (Node takes 0.5-1.1s to start here; the timeout's SIGTERM
  arrived before the child installed its handler), which is also why the
  tests now use 3000ms timeouts.
- (c) SIGTERM test does not isolate the signal change. REAL, now proven:
  with the `exec.ts` change stashed, both timeout tests fail (15s vitest
  timeout; old code waits the full 30s) and only the well-behaved test
  passes. The regression test discriminates old vs new code.
- (d) "Every menubar collector reads through execf" unverified. REAL,
  the claim was wrong. Checked each collector: memory, network, battery,
  storage, and os info read through `execf`; cpu is computed in process;
  temperature uses its own raw `execFile` call with a 5s timeout and is
  not covered here. Body now states the split with the file references.
- (e) Body: em-dash-heavy prose, "same guarantee" framing, defensive
  scope note. REAL. Body rewritten plain and short, no em dashes, no
  "same guarantee", scope stated as a fact instead of a defense.
