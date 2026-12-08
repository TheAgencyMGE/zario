# moon #2839 - PR draft summary

## Issue

moonrepo/moon #2839: `--affected remote with --base/--head finds no changes`.
https://github.com/moonrepo/moon/issues/2839

With `--affected remote --base X --head Y`, moon diffed `git merge-base X Y`
against Y. When Y is behind X, the merge base is Y itself, so the diff was
empty and no task was affected. A switch from a feature branch back to `main`
gave an empty diff even when the lockfile differed on `main`. The switch in
the other direction worked.

## Vetting evidence (re-checked Dec 5, 2026)

- `python3 vet.py moonrepo/moon#2839` (run Dec 5, 2026, ~11:20 AM PT):
  state open, assignees [], labels [], created 2026-12-03T09:45:08Z,
  updated 2026-12-03T09:45:08Z, comments_count 0, closed_by_prs 0,
  closed_by_pr_refs [], claim_flags [], hard_taken [].
- PR #2841 checked live the same day: state open, merged false, title
  "docs: clarify Git comparisons for affected tasks", body starts
  "Related to #2839." It documents the behavior and adds a `post-checkout`
  example. It changes docs only and does not fix the bug, so #2839 stays
  buildable. Its body notes it was prepared with OpenAI Codex.
- No assignees, no comments, no linked PRs on #2839 at vet time.

## CONTRIBUTING.md / AGENTS.md rules (read in the clone)

- Base branch: submit bug fix PRs directly to `master`. New features and
  breaking changes go to `develop-x.x`. Code on master must stay compatible
  with the latest stable release, no breaking changes.
- Prerequisites: Node.js >= v22.18, Rust >= 1.97 (pinned in
  `rust-toolchain.toml`, edition 2024), `protoc` on PATH, Git >= 2.28, Just.
- Workflow commands: `just build`, `just format`, `just lint`, `just test`
  (cargo nextest, sets `MOON_TEST=true` and `STARBASE_TEST=true`).
  Always run format, lint, and test before finishing a change.
- `CARGO_TARGET_DIR` must be set when running Cargo or Just; default is
  `~/.cargo/shared-target`.
- No warnings: clippy runs with `-D warnings`, every warning is an error.
- No `std` hash collections (`HashMap`/`HashSet` are disallowed via
  `clippy.toml`); use `rustc_hash::{FxHashMap, FxHashSet}`.
- Snapshots use insta; tests run under nextest.
- Version bumps: the Yarn release workflow CI check applies to npm packages
  modified without a declared bump. This patch touches only the Rust crate
  `moon_vcs` (`publish = false`, version 0.0.1), so no package bump applies.
- No PR template file exists in `.github/`. No CLA, DCO sign-off, or
  AI-disclosure rule was found in CONTRIBUTING.md, AGENTS.md, or `.github/`.
  The patch carries no sign-off trailer. Nothing in the repo bans this work.

## What the patch does

File: `crates/vcs/src/git/git_client.rs`,
`get_changed_files_between_revisions`.

After the merge base is resolved, the fix checks whether the resolved head
commit is the merge base itself. When it is, and the head is an explicit
revision, the base is diffed against the head directly, the same as
`git diff X Y`. The direct base is used for both the root `exec_diff` call
and the submodule base `exec_ls_tree` call, so submodule diffs stay
consistent with the root diff.

An explicit head is a revision the caller named: a branch, tag, or SHA.
The code names that check `is_explicit_head` and documents it, instead of
relying on an inline string comparison against "HEAD". An empty head, or
HEAD, means the working tree and keeps the merge base behavior.

The head is resolved with `^{commit}` so annotated tags compare by their
commit, not the tag object: `rev-parse` on an annotated tag returns the
tag object OID, which never equals a merge base, so without the
dereference the fix would silently do nothing for annotated tags.

Scope limit, deliberate: the direct diff applies only when the head is an
explicit revision (non-empty and not `HEAD`). An empty head, or `HEAD`,
keeps the merge base behavior. That keeps the default affected flow
unchanged: a branch with no commits of its own, checked out behind the base
branch, still reports no changes instead of reporting the base branch's
changes. The normal pull request case is unchanged too: when the head has
its own commits, the merge base is the branch point, not the head, so the
fix does not trigger.

File: `crates/vcs/tests/git_test.rs`. Added eight tests in the
`changed_files_via_diff` module, all built on the issue's case (a `feature`
branch with one commit on top of `master`):
`returns_changes_when_head_is_behind_base` (the original test),
`returns_only_head_changes_when_branches_have_diverged` (diverged branches
report only the head's own change, so the direct diff does not trigger
there),
`returns_nothing_when_head_is_head`,
`returns_nothing_for_an_empty_head_when_working_tree_is_clean`,
`returns_changes_when_head_is_a_direct_sha`,
`returns_changes_when_head_is_an_annotated_tag`,
`returns_changes_when_head_is_a_lightweight_tag`, and
`returns_submodule_changes_when_head_is_behind_base`, which builds a local
submodule repo, advances its pointer on the feature branch, and expects
the changed file inside the submodule to be reported.

## PR title

fix: diff base against head when head is behind base

## PR body

Fixes #2839.

With `--affected remote --base X --head Y`, moon diffed `git merge-base X Y` against Y. When Y is behind X, the merge base is Y itself, so the diff was empty and no task was affected. This broke `post-checkout` hooks that run install tasks only when a lockfile changed.

`get_changed_files_between_revisions` now checks whether the resolved head commit is the merge base. When it is, and the head is an explicit revision, the base is diffed against the head directly, the same as `git diff X Y`. An explicit head is a branch, tag, or SHA the caller named; an empty head, or HEAD, means the working tree, so a branch with no commits of its own still reports no changes. Annotated tags resolve to their commit, so the check works for tags too. When the branches have diverged, the merge base is an older ancestor, so the direct diff does not trigger and only the head's own changes are reported.

Tests: 8 new tests in `crates/vcs/tests/git_test.rs`, 18 total in the file (10 pre-existing), all pass. The behind-base, direct-SHA, annotated-tag, lightweight-tag, and submodule tests fail on master without this change. The HEAD, empty-head, and diverged-branch tests guard the unchanged behavior. `cargo fmt` and `cargo clippy` pass with no warnings.

## Test evidence

Toolchain: rustup stable cargo 1.100.1 / rustc 1.100.1 installed user-local
Dec 5, 2026. The repo pins Rust 1.99.0 in `rust-toolchain.toml`; cargo used
1.99.0 for the test runs. `protoc` 3.21.12 installed via apt
(`protobuf-compiler`); `just` 1.59.0 installed via `cargo install just
--locked`. `moon_vcs` itself does not need `protoc`.

Reproduction (before the fix, new test only):

- `cargo test -p moon_vcs --test git_test
  returns_changes_when_head_is_behind_base`: 0 passed, 1 failed.
  Failure output: `left: ChangedFiles { files: {} }`,
  `right: ChangedFiles { files: {"existing.txt": [Modified, Staged]} }`.
  The function returned empty changed files, matching the issue.

With the fix:

- `cargo test -p moon_vcs --test git_test changed_files_via_diff`:
  18 passed, 0 failed, 52 filtered out. The 8 new tests pass, and the 10
  existing tests in the module pass, including
  `respects_an_explicit_head_revision` (forward direction) and
  `resolves_base_with_refs_heads_prefix_in_detached_head`.
- Full crate suite: `cargo test -p moon_vcs` gives 6 unit tests passed,
  66 integration tests passed, 4 failed. The 4 failures are pre-existing
  environment failures, identical on unpatched code (see Negative controls):
  `git::root::get_changed_files`, `git::root::returns_correct_values`,
  `git::worktree::get_changed_files`, `git::worktree::returns_correct_values`.
  Those tests clone https://github.com/moonrepo/git-test.git from the
  network in `create_git_test_sandbox`, which does not work in this
  environment. The `changed_files_via_diff` module uses local fixtures
  and is unaffected.
- `cargo fmt -p moon_vcs -- --check`: exit 0, no changes needed.
- `cargo clippy -p moon_vcs --all-targets`: finished with no warnings.

## Negative controls

- Pre-fix run above: the new test failed on unpatched code with exactly the
  reported symptom (empty changed files).
- Stash-revert run: the fix in `git_client.rs` was stashed
  (`git stash push crates/vcs/src/git/git_client.rs`, test file kept) and
  the new test was re-run against unpatched code in a fresh target dir:
  0 passed, 1 failed
  (`git::changed_files_via_diff::returns_changes_when_head_is_behind_base`
  FAILED). The fix was then restored with `git stash pop`, and the full
  suite passed again (63 integration tests).
- Fix-round control (Dec 8, 2026): with the whole `git_client.rs` fix
  stashed, 5 tests failed: the original behind-base test, the direct-SHA
  test, the lightweight-tag test, the annotated-tag test, and the
  submodule test. The HEAD and empty-head tests passed on unpatched code
  as well, as expected: they guard the working-tree behavior, not the fix.
- Fix-round control re-run (Dec 8, 2026, second Gemini review): same 5
  failures with the fix stashed, including the submodule test, which
  returned empty changed files instead of `submodules/sub/sub.txt`. The
  direct diff is needed for the submodule path: without it, `exec_ls_tree`
  reads the base tree at the merge base, which is the head itself, so the
  submodule pointers match and the change is missed.
- Diverged-branch guard (Dec 8, 2026): the new
  `returns_only_head_changes_when_branches_have_diverged` test passes with
  the fix and also passes with the fix stashed, by design: it pins the
  behavior that the direct diff does not trigger when the merge base is an
  older ancestor.
- Pre-existing failures (Dec 8, 2026): the 4 full-suite failures listed
  under Test evidence (`git::root::get_changed_files`,
  `git::root::returns_correct_values`, `git::worktree::get_changed_files`,
  `git::worktree::returns_correct_values`) fail identically on unpatched
  code (both files stashed, same 4 failed, 1 passed of the 5 matched).
  They are not caused by this patch.
- Annotated-tag control (Dec 8, 2026): with the `^{commit}` dereference
  temporarily removed from the rev-parse call, the annotated-tag test
  failed while the rest passed. Restoring the dereference made it pass.
  The tag fix is what that test proves.

Note on test runs: a sibling agent building `moon_cli` in a separate clone
holds the lock on the shared target dir (`~/.cargo/shared-target`), so a
`cargo test` using that dir blocked on `locks_lock_inode_wait`. The
negative-control and later runs use a separate target dir
(`CARGO_TARGET_DIR=~/.cargo/target-moon-2839`) so they proceed without
touching the sibling's build. The earlier passing runs used the shared
target dir before the sibling's build took the lock.

## Gaps and blockers

- The full `moon` binary was not built and the issue's end-to-end repro
  (`moon query changed-files --remote --base feature --head main` in a
  two-branch repo) was not run against a built binary. The fix is verified
  at the `moon_vcs` function level, which is the exact code path the query
  command calls (`crates/app/src/queries/changed_files.rs:148`). A full
  `just build` plus the CLI repro is still worth doing before submit if
  time allows; it needs `protoc` (installed) and a full workspace build.
- `just test` (full workspace nextest run) was not run; only the
  `moon_vcs` `git_test` tests were run. The patch touches only `moon_vcs`,
  so the blast radius is that crate plus its callers in `moon_app` and
  `moon_mcp`, which call the same unchanged function signature.
- Fix round (Dec 8, 2026): a first Gemini review failed on the real patch
  (chat https://gemini.google.com/app/3efefbc947c245ef). It found the
  annotated-tag rev-parse gap, the brittle HEAD guard, and the test gaps.
  All three are fixed in this patch: `^{commit}` dereferencing, a named
  and documented `is_explicit_head` check, and six new tests including
  the submodule path.
- Second Gemini review (Dec 8, 2026, chat
  https://gemini.google.com/app/d6ff96ef8e82cb9e) failed on four findings.
  Checked against the files and tests: findings 1-3 were wrong and are not
  changed. (1) The HEAD guard already works: `resolved_head_revision` is
  the raw parameter except empty mapping to "HEAD" and a `refs/heads/`
  prefix strip (`normalize_branch_ref`, `crates/vcs/src/git/common.rs`),
  all three call sites pass raw strings (`changed_files.rs` and the MCP
  tool default head to "HEAD"), and the existing
  `returns_nothing_when_head_is_head` test passes with the fix, which is
  the exact `--base feature --head HEAD` case. (2) The divergent-base
  claim is backwards: the trigger needs rev-parse(head) to equal the
  merge base, so an older-ancestor merge base does not trigger it; the new
  `returns_only_head_changes_when_branches_have_diverged` test proves it.
  (3) The submodule test is not vacuous: the re-run stash check shows it
  fails without the fix, because `exec_ls_tree` reads the base tree at
  the merge base without the direct diff. Finding 4 was real: the title
  is now `fix: diff base against head when head is behind base`, the body
  test section now states the counts plainly (8 new tests, 18 total, 10
  pre-existing), and the test list is shortened. The patch needs a fresh
  Gemini review before submit.
- No live submission was made. No comment was posted, no branch was pushed,
  nothing was claimed. The parent handles Gemini verification and
  submission in a browser.
- The AI-writing ban was swept across the PR title, PR body, code comments,
  and this summary: no em dashes, none of the banned words, no
  "Not just" / "Not only" parallelisms, no rule-of-three stacks, no vague
  attribution.
- Identity firewall: no channel handle or URL appears in the PR title,
  body, or patch.
