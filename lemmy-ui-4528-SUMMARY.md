# LemmyNet/lemmy-ui #4528: Document code conventions and PR checklist in CONTRIBUTING.md

## Issue

- URL: https://github.com/LemmyNet/lemmy-ui/issues/4528
- Title: docs: document code conventions and PR checklist in CONTRIBUTING.md
- Repo: LemmyNet/lemmy-ui, TypeScript/React, base branch main
- Base commit: b76f12980d85c5ecde93a0671ea9f393c9c3e46d

## Vetting evidence (re-run Dec 8, 2026, ~08:02 PT)

Ran `python3 vet.py LemmyNet/lemmy-ui#4528` in `~/workspace/claude-oss-100/`:

- State: open
- Assignees: none
- Closing PRs: 0
- Comments: 0, no claim flags
- Labels: none
- Created 2026-12-07T20:07:32Z, unchanged since creation

Clean. No assignee, no linked PR, no claim, not closed. The issue body lists the conventions from recent PR reviews; the full text was read back from the issue page.

No CLA, DCO, claim process, or AI-use rule recorded for this repo. CONTRIBUTING.md defers to https://join-lemmy.org/docs/contributors/01-overview.html. No claim comment was posted, per the task (build only, do not submit or claim).

## What changed and why

One file, `CONTRIBUTING.md`, 34 lines added, nothing removed. The file was three lines that only linked out to the contributor docs. The patch adds a "Code conventions" section and a "PR checklist" section, using the exact convention list from the issue body, grouped under the same headings the issue uses (TypeScript and props, Components and functions, State and async loading, CSS and Bootstrap).

Grounding checked in the clone before writing:

- `type XProps = {...}` is the dominant pattern in `src` (for example `src/shared/components/app/app.tsx`, `src/shared/components/comment/comment-node.tsx`).
- `classNames({...})` object syntax is used in the codebase (for example `src/shared/components/comment/comment-node.tsx`, `src/shared/components/app/navbar.tsx`); no `condition && "class"` occurrences were found in `src`.
- Bootstrap responsive utilities are used in the codebase (`d-none d-lg-block` in `src/shared/components/app/navbar.tsx`).
- `loading` is passed as a prop from parents (for example `src/shared/components/comment/comment-form.tsx`) and `itemLoading` exists in `src/shared/utils/types.ts`.
- Recent merged PRs reviewed: #4495 (mobile navbar offcanvas, merged Dec 3, 2026), #4492 (responsive communities page, merged Dec 1, 2026), #4510, #4484. The offcanvas work in #4495 matches the Bootstrap utilities convention in the issue.
- Only one test file exists in the repo (`src/shared/utils/media.test.ts`, run by `pnpm test`), so the checklist says tests are added or updated "where the repo has tests for the changed area" instead of claiming broader test coverage.

## Exact PR title

docs: document code conventions and PR checklist in CONTRIBUTING.md

## Exact PR body

Fixes #4528

CONTRIBUTING.md only linked out to the contributor docs, so the conventions reviewers enforce in PR review were nowhere in the repo. This adds them to CONTRIBUTING.md, grouped the same way the issue lists them: TypeScript and props, components and functions, state and async loading, and CSS and Bootstrap. It also adds a short PR checklist (`pnpm lint`, the conventions above, tests where the repo has them, screenshots for UI changes).

I checked the conventions against the code in `src` before writing them: `type` prop types, `classNames({...})` object syntax, Bootstrap responsive utilities, and `loading` passed as a prop are all already in use.

Test evidence: no repo check covers CONTRIBUTING.md. `pnpm lint` runs translations, `tsc`, ESLint, and `prettier --check` over `src`, README.md, package.json, and config files, none of which include CONTRIBUTING.md. I verified the Markdown renders with pandoc (both new sections and all list items render) and ran prettier with the repo options on the changed file and on the original file: both pass, so the change adds no formatting problem.

## Test evidence, read back

- Pandoc render of the changed CONTRIBUTING.md: OK. Output has 2 `h2` sections (Code conventions, PR checklist) and all 15 list items render, including the 4 checklist items.
- Prettier check (repo options `arrow-parens avoid`, `semi true`, run with `--no-config` because the repo plugin `prettier-plugin-packagejson` is not installed without `node_modules`): changed file passes, original file passes. Negative control: identical result before and after the change, so no formatting regression.
- Repo lint gate coverage: `pnpm lint` does not cover CONTRIBUTING.md (prettier:check list is `src/**/*.{ts,tsx,js,mjs,css,scss}`, README.md, package.json, webpack.config.js, tsconfig.json, eslint.config.mjs, generate_translations.js, .prettierrc.json). No install or full lint run was done; nothing in the patch touches code, so `tsc` and ESLint are unaffected.
- No test run applies: the change is docs-only and the repo has one test file (`src/shared/utils/media.test.ts`) unrelated to this file.

## Status

Draft only. Nothing submitted, pushed, or posted. No claim comment made. Patch file: `lemmy-ui-4528.patch` in this directory, diff against base commit b76f12980d85c5ecde93a0671ea9f393c9c3e46d. Work clone: `~/workspace/claude-oss-100/.scratch/lemmy-4528`.
