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

One file, `CONTRIBUTING.md`, 35 lines added, nothing removed. The file was three lines that only linked out to the contributor docs. The patch adds a "Code conventions" section and a "PR checklist" section, using the exact convention list from the issue body, grouped under the same headings the issue uses (TypeScript and props, Components and functions, State and async loading, CSS and Bootstrap). The issue lists 11 rules, not 13.

Fix round (Dec 8, 2026, same day): added `pnpm test` to the checklist (the test command is `node --test "src/**/*.test.ts"` in package.json), softened the Bootstrap bullet from "Use ... instead of custom CSS" to "Prefer ... over custom CSS", and changed the intro to say the conventions come from recent PR reviews. The other Gemini findings did not hold up; see the fix-round verdicts below.

Grounding checked in the clone before writing:

- `type XProps = {...}` is the dominant pattern in `src` (for example `src/shared/components/app/app.tsx`, `src/shared/components/comment/comment-node.tsx`).
- `classNames({...})` object syntax is used in the codebase (for example `src/shared/components/comment/comment-node.tsx`, `src/shared/components/app/navbar.tsx`); `condition && "class"` also occurs in a few places (comment-node.tsx:975, notifications.tsx:467, post-form.tsx:319), so the doc keeps the rule as review guidance rather than claiming the code already follows it.
- Bootstrap responsive utilities are used in the codebase (`d-none d-lg-block` in `src/shared/components/app/navbar.tsx`).
- `loading` is passed as a prop from parents (for example `src/shared/components/comment/comment-form.tsx`) and `itemLoading` exists in `src/shared/utils/types.ts`.
- Recent merged PRs reviewed: #4495 (mobile navbar offcanvas, merged Dec 3, 2026), #4492 (responsive communities page, merged Dec 1, 2026), #4510, #4484. The offcanvas work in #4495 matches the Bootstrap utilities convention in the issue.
- Only one test file exists in the repo (`src/shared/utils/media.test.ts`, run by `pnpm test`), so the checklist says tests are added or updated "where the repo has tests for the changed area" instead of claiming broader test coverage.

## Fix-round verdicts (Dec 8, 2026, checked in a fresh clone at the base commit)

1. Orphaned fork sentence: wrong. The base CONTRIBUTING.md is 3 lines and has no "fork" sentence anywhere (grep for "fork" finds nothing). Nothing to move.
2. Checklist omits the test command: real. `pnpm test` runs `node --test "src/**/*.test.ts"`. Added "- [ ] `pnpm test` passes." to the checklist.
3. Loading rule conflicts with "keep state in the component that owns it": wrong. No such second bullet exists in the issue or the patch, and the loading rule is the issue text verbatim. It matches the dominant pattern in `src` (`loading?: boolean` props in many components, `loading={this.props.loading}` passed down in comment-form.tsx). Left as written.
4. "Instead of media queries" as an absolute ban: wrong as stated. The patch never said "media queries" and no preceding bullet said "before writing custom CSS". The bullet did say "instead of custom CSS", which reads as a ban while the repo ships custom theme CSS with `@media` rules. Softened to "Prefer ... over custom CSS or custom JS breakpoint logic".
5. `setupStore` rule vague with no reference: wrong. No `setupStore` bullet exists in the issue or the patch, and `setupStore` appears nowhere in the repo. Nothing to fix.
6. Body paragraph 3 read like a verification log: real. Pandoc does not verify GitHub-flavored Markdown rendering or anchors, and the prettier result on the unmodified file was padding. Rewrote the paragraph with only the honest evidence.
7. Body paragraph 1 over-explained by listing all four headings: real. Trimmed to one sentence with no heading list.
8. Body paragraph 2 claimed conventions were checked against `src` but cited 4 of the rules: real. The count is 11 rules, not 13. Softened the claim: the body now says the conventions are the list from #4528 and notes they are review guidance, not rules the current code already follows everywhere.

Latent check (src and ESLint vs the 11 rules): the grouping matches issue #4528 exactly, all 11 rules verbatim. `pnpm lint` does run translations, `tsc`, ESLint, and prettier, confirmed in package.json scripts. ESLint enforces none of the 11 rules (its restricted rules cover imports, `getElementById`/`querySelector`, and `removeEventListener` only), so the doc line "not enforced by ESLint" is correct. But several rules describe review direction rather than current code: `interface` appears in 112 files under `src` (vs 148 `type XProps` uses), stateless class components exist (Footer, CommentForm, CommentNodes, AnonymousGuard), early returns are common (offcanvas.tsx, markdown-textarea.tsx), and `condition && "class"` does occur in `src` (comment-node.tsx:975, notifications.tsx:467, post-form.tsx:319). Correction to the original vetting note: the claim that no `condition && "class"` occurrences were found in `src` was wrong. The PR body now says this plainly instead of claiming the conventions are all already in use.

## Exact PR title

docs: document code conventions and PR checklist in CONTRIBUTING.md

## Exact PR body

Fixes #4528

CONTRIBUTING.md only linked out to the contributor docs, so the conventions reviewers ask for in PR review were nowhere in the repo. This adds a code conventions section and a short PR checklist to CONTRIBUTING.md. The checklist asks for `pnpm lint`, `pnpm test`, the conventions above, tests where the repo has them, and screenshots for UI changes.

The conventions are the list from #4528, grouped the same way the issue lists them. They are review guidance, not rules the current code already follows everywhere: `interface` is still used in `src`, early returns appear in places, and a few components use `condition && "class"`.

No repo check covers CONTRIBUTING.md. `pnpm lint` runs translations, `tsc`, ESLint, and `prettier --check` over `src`, README.md, package.json, and config files, none of which include CONTRIBUTING.md. I checked the Markdown parses with pandoc and ran prettier with the repo options on the changed file; it passes.

## Test evidence, read back

- Pandoc render of the changed CONTRIBUTING.md: OK. Output has 2 `h2` sections (Code conventions, PR checklist) and all 16 list items render, including the 5 checklist items.
- Prettier check (repo options `arrow-parens avoid`, `semi true`, run with `--no-config` because the repo plugin `prettier-plugin-packagejson` is not installed without `node_modules`): changed file passes.
- Repo lint gate coverage: `pnpm lint` does not cover CONTRIBUTING.md (prettier:check list is `src/**/*.{ts,tsx,js,mjs,css,scss}`, README.md, package.json, webpack.config.js, tsconfig.json, eslint.config.mjs, generate_translations.js, .prettierrc.json). No install or full lint run was done; nothing in the patch touches code, so `tsc` and ESLint are unaffected.
- Patch re-verified after the fix round: `git apply --check` passes on a fresh worktree at the base commit, and the applied file matches the fix-round clone byte for byte. New stat: 1 file, CONTRIBUTING.md, +35/-0.
- No test run applies: the change is docs-only and the repo has one test file (`src/shared/utils/media.test.ts`) unrelated to this file.

## Status

Draft only. Nothing submitted, pushed, or posted. No claim comment made. Patch file: `lemmy-ui-4528.patch` in this directory, diff against base commit b76f12980d85c5ecde93a0671ea9f393c9c3e46d, regenerated after the fix round (1 file, +35/-0). Work clone: `~/workspace/claude-oss-100/.scratch/lemmy-ui-4528-fixround`. Ready for Gemini re-verification.
