# navikt/aksel #5464 — ExpansionCard heading margin-top — build summary

Patch: [aksel-5464.patch](sandbox://workspace/claude-oss-100/builds/aksel-5464/aksel-5464.patch)
Work clone: `~/workspace/claude-oss-100/.scratch/aksel-5464/repo` (fresh depth-1 clone, base `main`)
Date built: Dec 5, 2026. Status: submission-ready draft. Nothing was submitted, claimed, pushed, or posted.

## Vetting evidence

`python3 vet.py navikt/aksel#5464` (run Dec 5, 2026, ~11:20 AM PT) returned:
- state: open, assignees: [], labels: [], closed_by_prs: 0, closed_by_pr_refs: []
- created 2026-10-27T09:15:50Z, updated 2026-10-28T13:02:14Z
- comments_count: 2, claim_flags: [], hard_taken: []
- Issue title: `[Rapporter en bug] Aksel-artikkel: ExpansionCard`
- Issue body (full): "Tror margin over overskriften i eksemplet \"icon\" er en bug." plus a screenshot of the Aksel docs icon example with the heading inspected in devtools. The screenshot shows the `h3.aksel-expansioncard__title--medium` with an 8px top margin (box model at the bottom of the screenshot reads margin 8 on top) and an orange margin band above the heading "Utbetaling av sykepenger", next to the plant icon.
- Comment 1, sjur-gr, 2026-10-27: "Så nå at alle overskriftene har en margin top" ("Just now saw that all headings have a margin top").
- Comment 2, KenAJoh, 2026-10-28: "Margin-top er lagt til slik at heading aligner visuelt med åpne knappen" ("Margin-top was added so the heading aligns visually with the open button").

No maintainer said the margin is wrong in the default layout, and no maintainer proposed a fix direction. The fix keeps the margin where KenAJoh said it belongs (heading lined up with the open button) and removes it where it leaks into a custom layout.

## What the bug is

`ExpansionCard.Title` renders an `h3` with classes `aksel-expansioncard__title--small|medium|large`. In `@navikt/core/css/src/expansioncard.css` the margin rules applied to every title in the card:

- small: `margin-top: 0.625rem`
- medium: `margin-top: var(--ax-space-8)` (8px, confirmed in the issue screenshot)
- large: `margin-top: var(--ax-space-4)`

`.aksel-heading` itself sets `margin: 0`, so these three rules are the only source of the top margin.

The margin exists to line the heading up with the 3rem open button in the header. In the icon example (`aksel.nav.no/website/pages/eksempler/expansioncard/icon.tsx`) the title is nested in a `HStack` with `align="center"` next to a 3rem icon, inside a plain `div`. The margin collapses out of that `div` and pushes the heading down, leaving a gap above it. The same nested pattern is in the Storybook `Icon` story (`ExpansionCard.stories.tsx`). All other website examples and stories place the title directly in the header, where the margin is wanted.

## CONTRIBUTING.md rules (read from the clone)

- Package manager is yarn. Non-NAV contributors use `yarn workspaces focus aksel @navikt/aksel-icons @navikt/ds-tokens @navikt/ds-css @navikt/ds-react @navikt/ds-tailwind @navikt/aksel @navikt/aksel-stylelint` instead of `yarn install`, because the website depends on non-public packages. A GitHub PAT with `read:packages` is needed for the GitHub Package Registry.
- PR titles use `<type>(<scope>): <description>`, for example `fix(Combobox): make listbox unfocusable`. Types: `feat`, `fix`, `perf`, `docs`, `refactor`, `test`, `chore`.
- `changeset` is used for package versioning.
- Components are tested with Vitest + React Testing Library. Commits run Prettier on changed files plus a linter. PRs run tests, linter, and visual regression tests.
- No claim or assignment requirement is stated. No CLA is mentioned anywhere in CONTRIBUTING.md, README.md, or the repo root. No DCO sign-off trailer is required, so no name is in the patch.
- Base branch is `main`.

## What the patch does (4 files, +241 / -6)

1. `@navikt/core/css/src/expansioncard.css`
   - The three title margin rules now target `.aksel-expansioncard__header-content > .aksel-expansioncard__title--small|medium|large`, with the same margin values as before (0.625rem, `var(--ax-space-8)`, `var(--ax-space-4)`).
   - The small-card overrides are scoped the same way: the small title rule and the medium/large zeroing rule now require `.aksel-expansioncard__header-content` in the selector.
   - A comment above the rules states the intent: the margin lines the heading up with the open button and only applies to a title placed directly in the header content.
2. `@navikt/core/react/src/expansion-card/header/ExpansionCardHeader.tsx`
   - The header content wrapper `<div>{children}</div>` is now `<div className="aksel-expansioncard__header-content">{children}</div>`. No other markup changed.
3. `@navikt/core/react/src/expansion-card/ExpansionCard.test.tsx` (new, 225 lines)
   - First unit test file for ExpansionCard. The component had no test file before.
   - 4 tests: direct title sits in the header content wrapper; nested title (icon pattern) is not a direct child of that wrapper; header button toggles `aria-expanded` false/true/false; stylesheet scoping test described below.
   - The stylesheet test reads the real `expansioncard.css`, walks its rules with a small brace-matching parser that expands `&` nesting, and asserts that every rule setting `margin-top` on a title selector contains `aksel-expansioncard__header-content`, plus the exact expected values for all five rules (base small/medium/large, small-card small, small-card medium/large zeroing).
4. `.changeset/expansion-card-title-margin.md` (new)
   - Patch changeset for `@navikt/ds-css` and `@navikt/ds-react`.

Default layouts render as before. Only nested titles change: they lose the top margin and align with their own layout.

## Exact PR title

```
fix(ExpansionCard): scope title top margin to direct header content
```

## Exact PR body

```
Fixes #5464.

The title top margin in ExpansionCard lines the heading up with the open button. The rules applied to every title in the card, including titles nested in a custom layout. In the icon example the title sits in a HStack next to a 3rem icon, so the 8px top margin pushed the heading down and left a gap above it.

This change scopes the three title margin rules to titles placed directly in the header content. ExpansionCard.Header now marks its content wrapper with the aksel-expansioncard__header-content class, and the margin rules target that class. Titles in the default layout render as before. Titles nested in a custom layout get no top margin and align with that layout instead. The small size overrides are scoped the same way.

- expansioncard.css scopes the title margin rules to children of the header content wrapper
- ExpansionCardHeader.tsx adds the aksel-expansioncard__header-content class to the header content wrapper
- ExpansionCard.test.tsx adds tests for the header structure, the toggle, and the stylesheet scoping
- expansion-card-title-margin.md adds a patch changeset for @navikt/ds-css and @navikt/ds-react

Tests: vitest run -c tests/vitest.config.mts --root=. src/expansion-card/ExpansionCard.test.tsx, run from @navikt/core/react. 4 passed, 0 failed, no type errors.
```

## Test evidence

Test command (run from `@navikt/core/react` in the work clone, with the repo's own vitest config, typecheck left on):

```
TZ=UTC vitest run -c tests/vitest.config.mts --root=. src/expansion-card/ExpansionCard.test.tsx
```

Final run, Dec 5, 2026, 19:35 PT: exit 0, 1 test file passed, 4 tests passed, 0 failed, Type Errors: no errors. Duration 1.77s. The 4 tests are the ones listed above. Prettier check passed on all three code files after one `--write` pass on the test file.

### Negative controls (both failed as designed, then restored)

1. CSS reverted to the original unscoped rules, React fix kept: 1 failed, 3 passed. The failing test was the stylesheet scoping test. Restored the fixed CSS.
2. React wrapper class reverted, CSS fix kept: 1 failed, 3 passed. The failing test was "title placed directly in Header sits in the header content wrapper". Restored the fixed TSX.
3. Full run after both restores: 4 passed, 0 failed, no type errors.

### A check that did not work (kept out of the patch)

A scratch test imported the real `expansioncard.css` and read `getComputedStyle(title).marginTop` in jsdom. Both the direct title and the nested title returned `18.72px`, which is jsdom's default `h3` margin (`1em` at `1.17em` font size), not the stylesheet value. jsdom does not apply this stylesheet, so computed-style assertions cannot test this CSS here. The scratch test was deleted. The committed stylesheet test reads and parses the CSS file instead, and the repo's visual regression tests (Chromatic, Icon story) remain the normal safety net for the rendered result.

## Gaps and blockers

- The repo's documented install does not work on this VM. Yarn 4.18.0 (vendored in the clone) crashes on Node v24.22.1 with `The onCancel handler was attached after the promise settled` during the fetch step, tried twice, with and without proxy env vars. The egress proxy itself works: Node `fetch` to `registry.yarnpkg.com` returned 200.
- `npm install` with the repo's workspaces fails in two ways: system npm 10.9.4 rejects the `workspace:*` protocol, and npm 11 fails building the ideal tree for `aksel.nav.no/website` (`aksel-sanity-studio: workspace:*`). No GitHub PAT was available for the registry, so the documented path could not be completed.
- Tests ran through a scratch harness instead: `~/workspace/claude-oss-100/.scratch/aksel-5464/harness/` with npm 11, React 19.3.1, Vitest 5.1.1, jsdom 31.0.1, and Testing Library versions matching the repo's `package.json`, plus stub packages for `@navikt/aksel-icons` (only `ChevronDownIcon`, because the real package ships no `dist/` in a fresh clone without its build) and `@navikt/ds-tokens` (only the `types.ts` type unions, copied verbatim). The harness is outside the repo and is not in the patch. The repo's own `yarn test` for `@navikt/ds-react` (metadata generation plus the full suite plus `tsc` build check) was not run. The full ds-react suite was not run, only the new ExpansionCard test file.
- Stylelint and oxlint were not run: they need the repo's full toolchain, which the broken yarn install blocked. Prettier was run and passes on all changed files.
- No visual check was done. The Icon story and the website icon example are covered by the repo's Chromatic visual tests on PRs; that check happens on the maintainer side.
- The fix direction was not confirmed by a maintainer. The two issue comments only establish that the margin is intentional for button alignment (KenAJoh) and that it applies to all headings (sjur-gr). If a maintainer prefers a different fix (for example, changing only the icon example), this PR would need rework.
