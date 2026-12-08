# Raycast #33245 - Copy Path: support Crest Browser

## Status

Built, tested, ready as a PR draft. Nothing submitted, no PR opened, no comment posted, no browser task started.

## Issue

https://github.com/raycast/extensions/issues/33245
"[Copy Path] Add support for Crest Browser", opened Nov 6, 2026. Copy Path cannot
copy the active tab URL from Crest Browser. The reporter says Crest is not in
the extension's supported browser list.

## Vetting evidence (live, Dec 8, 2026)

`python3 vet.py raycast/extensions#33245` (GitHub connector `issue_read` get):
open, assignees none, 0 closing PRs, 0 comments, no claim flags. Clean.

## Why Crest fails today (verified in code and in Crest's own repo)

Copy Path tries a generic Chromium AppleScript (`tell application "<name>"`,
`URL of active tab of front window`) for any frontmost app, so there is no
browser list to add Crest to. The generic script fails for Crest because Crest
is a native SwiftUI app that embeds Chromium WebContents as a library; it has
no Chromium scripting dictionary, so `tell application "Crest"` cannot ask it
for the active tab. Crest's own repo (`crest-browser/Crest`) has no scripting
definition file, and its Mac app bundle identifier is `com.pauldavis.crest`
(confirmed in `ci_scripts/ci_post_xcodebuild.sh` and
`Scripts/validate-identity.sh`: `CREST_MAC_BUNDLE_IDENTIFIER com.pauldavis.crest`).

The fix mirrors what the extension already does for Arc's Little Arc windows
and Peek previews: read the URL of the focused web area (`AXWebArea` /
`AXURL`) through the macOS Accessibility API.

## Contribution guide findings (read live, Dec 8, 2026)

- `CONTRIBUTING.md` at repo root: short guide pointing to
  developers.raycast.com ("Create Your First Extension" / "Contribute to an
  Extension") plus the Raycast Community and Extension guidelines.
- Read the full "Prepare an Extension for Store" guide and the "Publish an
  Extension" guide on developers.raycast.com. CHANGELOG entries use the
  `{PR_MERGE_DATE}` placeholder; `npm run build` validates the distribution
  build; `npm run lint` runs the checks that also run in CI.
- No CLA, no DCO, no AI-disclosure rule, no claim or assignment requirement
  anywhere in the guide or the PR template. The change is small and follows
  the extension's existing Arc pattern, so no author sign-off step applies
  (the guide asks for sign-off only for significant contributions).
- PR template checklist applies. Base branch `main`.
- Test/lint commands for this extension (`package.json`): `npm test`
  (`node --test tests/*.test.cjs`), `npm run lint` (`ray lint`),
  `npm run build` (`ray build -e dist`).

## The fix (9 files, +195/-9)

- `src/utils/constants.ts`: add `crestBundleId = "com.pauldavis.crest"`.
- `src/utils/applescript-utils.ts`: the Arc focused-page JXA script is now
  built by `buildFocusedPageUrlScript(bundleId)`; Arc keeps the same script
  and Crest gets one that looks up `com.pauldavis.crest`. Added
  `scriptCrestFocusedPageUrl` and `getCrestFocusedPageUrl`, sharing the
  `getFocusedPageUrl` helper with the Arc getter. The two builder calls use
  the `arcBundleId` and `crestBundleId` constants instead of hardcoded
  literals.
- `src/utils/common-utils.ts`: start the Crest read when Crest is frontmost
  (`startReads`), and try it in `tryCopyBrowserUrl` before the Chromium and
  WebKit scripts.
- `tests/crest-focused-page.test.cjs`: 7 new tests, same `node:test` + mocked
  `runAppleScript` pattern as `tests/chromium-instance.test.cjs`. The Crest
  script test also asserts the script never mentions Arc's bundle id, and
  the getter test asserts the 5000 ms timeout. The `./constants` mock reads
  the real values from `constants.ts`, so it cannot drift from the file the
  extension ships.
- `tests/read-order.test.cjs`: 4 new dispatch tests covering `startReads`
  and `tryCopyBrowserUrl`: Crest starts its focused-page read first, the
  Crest URL wins over the Chromium one, the Arc URL wins over the Chromium
  one, and a Crest read that reports nothing falls back to Chromium.
- `tests/chromium-instance.test.cjs`, `tests/notion-link.test.cjs`: mock
  `./constants` the same way, because `applescript-utils.ts` now imports it.
  No test behavior changed in those files.
- `README.md`: Crest added to the supported browser list, with a line noting
  the Accessibility API read.
- `CHANGELOG.md`: `## [Support Crest Browser] - {PR_MERGE_DATE}` entry.

No portfolio homepage, no SHIFT link, no new dependency, no asset change.

## Test evidence (real numbers, Linux VM)

Worktree: `~/workspace/claude-oss-100/.scratch/raycast-33245-work`, base
`ae29937108f5695d593bef7834bc090ad0db76f3`.

- Baseline before the change: `npm test`: 79 tests, 76 pass, 0 fail,
  3 skipped.
- After the change: `npm test`: 90 tests, 87 pass, 0 fail, 3 skipped
  (same 3 skipped as baseline). The 11 new tests all pass: 7 cover the
  Crest script and getter, 4 cover the dispatch.
- Negative control: with `src/utils/applescript-utils.ts` stashed, the new
  Crest test file gives 7 tests, 1 pass, 6 fail
  (`getCrestFocusedPageUrl is not a function`). The 1 pass is the Arc
  regression test, which passes with and without the fix. Fix restored
  with `git stash pop`. (Stashing all of `src/` instead also fails all 7,
  because the test's `./constants` mock reads `crestBundleId` from
  `constants.ts` and it is gone too.)
- `npx eslint` on the 3 changed source files: clean. `npm run lint`
  (`ray lint`): "no linting issues found".
- `npm run build` (`ray build -e dist`): "built extension successfully".
- `npx tsc --noEmit`: clean in the worktree after `npm run build`
  generated `raycast-env.d.ts`; on a clean tree without that generated
  file it shows the same one pre-existing error as before
  (`src/types/preferences.ts: Cannot find name 'Preferences'`), identical
  on the clean tree. `ray build` type-checks clean.
- `npx prettier --check` on all 9 changed files: clean.
- Patch verified on a fresh worktree at the same base commit:
  `git apply --check` passed, patch applied, `npm test` there gives the same
  90 tests, 87 pass, 0 fail, 3 skipped.

## Honest limits

- The distribution build compiled (`npm run build`), but it was not tested in
  Raycast: no Raycast app and no macOS on this Linux VM. The PR body leaves
  that checklist item unchecked.
- There is no Crest install on this machine, so the Accessibility API read
  against a live Crest window is unverified. What is verified: the bundle id
  comes from Crest's own CI scripts, the script shape is the same one the
  extension already ships for Arc, and the mocked tests cover the script text,
  the getter, and the error paths.
- `ray build` created `dist/` and `raycast-env.d.ts` in the worktree; both are
  gitignored and are not in the patch.
- Out of scope, pre-existing behavior left alone: `startReads` still starts
  the Chromium read for Crest as well as the Crest read, the same as it does
  for Arc. The Chromium read answers empty for Crest, so the Crest URL wins.
  Changing that start order is not part of this fix.

## Patch

`~/workspace/claude-oss-100/builds/raycast-33245/raycast-33245.patch`
(384 lines, 9 files, +195/-9, base `ae299371`).

## PR title (exact)

[Copy Path] Support Crest Browser

## PR body (exact)

```
## Description

Fixes #33245

Copy Path could not copy the active tab URL from Crest Browser. Crest is a
native app that embeds Chromium, so it has no Chromium scripting dictionary
and `tell application "Crest"` cannot ask it for the active tab. The command
fell through to the unsupported-app path.

This change reads the URL of the focused web area through the macOS
Accessibility API, the same way the extension already reads Arc's Little Arc
windows and Peek previews. The Arc script is now built by a shared builder
that takes the bundle identifier, so Arc keeps the same script and Crest gets
one that looks up `com.pauldavis.crest`. The command starts the Crest read
when Crest is frontmost and tries it before the Chromium and WebKit scripts.

Tested with `npm test` in the extension: 90 tests, 87 pass, 0 fail, 3 skipped
(the same 3 skipped as before the change). 11 of the tests are new: 7 cover
the Crest script and getter, 4 cover the startReads and tryCopyBrowserUrl
dispatch. With the fix stashed, 6 of the 7 script and getter tests fail.
`npm run lint` reports no issues and `npm run build` completes. The
distribution build was not run in Raycast, and there is no Crest install on
this Linux machine, so the live read against Crest still needs a check on a
Mac with Crest installed.

## Checklist

- [x] I read the [extension guidelines](https://developers.raycast.com/basics/prepare-an-extension-for-store)
- [x] I read the [documentation about publishing](https://developers.raycast.com/basics/publish-an-extension)
- [ ] I ran `npm run build` and [tested this distribution build in Raycast](https://developers.raycast.com/basics/prepare-an-extension-for-store#metadata-and-configuration)
- [x] I checked that files in the `assets` folder are used by the extension itself
- [x] I checked that assets used in the `README` are located outside the metadata folder if they were not generated with our [metadata tool](https://developers.raycast.com/basics/prepare-an-extension-for-store#how-to-use-it)

No assets were added or changed in this PR, so the two asset items hold as they stand.
```

## Mining notes (what was checked and dropped)

- #34626 Bhagavad Gita API URLs: taken, closing PR #34664 open.
- #34456 Cursor/Grok Build: taken, closing PR #34669 open.
- #34502 Ego Lite IME: taken, closing PR #34534 open.
- #33141 Repository Manager worktrees: taken, PR #33142 open by arielrahamim.
- #31966 T3 Code protocol header: already fixed at this base; the header logic
  and the WebSocket transport are in `src/t3.ts`, and the author said so in a
  comment.
- #34287 Set Audio Device numeric IDs: already fixed at this base;
  `toDevice` normalizes helper JSON ids to strings, `DeviceList` stringifies
  deeplink ids, CHANGELOG Dec 3, 2026 entry covers the exact symptom.
- #33317 / #33339 GitLab punycode: already fixed by merged PR #33299
  (Nov 10, 2026); the issues were never closed.
- #31984 Wayback Machine Availability API: already implemented at this base
  behind the `checkForSnapshots` preference (Jan 2026); the Availability API
  returns only contentful captures, verified live with curl.
- #34601 Clipboard Type `!` typed as `1` in Windows RDP: open and unclaimed,
  but the fix would sit in the macOS-only JXA event-posting script with no
  way to verify it on Linux. Skipped per the macOS-testing rule.
- #34569 Agent Usage Antigravity, #34481 Auto Quit App, #34130 Bitwarden,
  #34020 Coffee: need a macOS app, an account, or hardware to reproduce.
  Skipped.
