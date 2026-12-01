---
title: "Git Multi-Repo Sync: Test Protocol and Results Matrix"
description: "The fixed sequence of scenarios used to test every Git multi-repo sync tool, the pass criteria, and the results observed so far per tool."
abstract: "Reference for the test sequence (fixture, 11 scenarios, pass criteria) applied identically to submodules, subtree, git-subrepo, Josh, git filter-repo and Copybara, with the observed results per tool."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync: Test Protocol and Results Matrix

## 📘 Purpose & Scope

This page is the fixed reference for how the sync tools described in
[Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
are tested, and what has been observed so far. It lists the fixture, the scenarios, the pass
criteria and a results matrix. Command sequences with their real output live in one how-to page
per tool; the concepts live in the explanation page.

Assumptions that shape the protocol:

- **A** is the private repository (contains `app/` and `specs/`); **B** is the customer-facing
  repository (must contain `app/` only).
- **Both repositories receive commits.** Developers outside the company work on B, so changes must
  flow A → B and B → A.
- **Commit messages and metadata can be sensitive.** A private identifier or description in a
  commit message that reaches B counts as a failure.

## Test environment

Every run uses a throw-away sandbox, so results are repeatable:

- an isolated Git configuration (`GIT_CONFIG_GLOBAL` pointing to a temporary file,
  `GIT_CONFIG_SYSTEM=/dev/null`) with commit signing off;
- repositories created on the local file system (bare repository for B);
- tool versions recorded at the top of each how-to page (Git 2.56 for the runs so far; Josh
  `26.05.08` from nixpkgs, run with `nix shell nixpkgs#josh`).

## Fixture

| Element | Content |
|---|---|
| Paths | `app/` (public) and `specs/` (private) |
| Commits | one touching only `app/`; one touching only `specs/`; one **mixed** commit touching both, whose message names a private ticket; one adding a secret that a later commit removes |
| Metadata | a tag and a branch whose names are private; an author email that is not public |

> [!NOTE]
> The runs recorded so far used **fixture v0**: the first three commit kinds only, with no
> secret-then-removed commit, no private tag or branch, and no private author email. Rows that
> depend on the missing elements are marked partial until they are re-run on the full fixture.

## Scenarios and pass criteria

**Tree check** (used by S2 and S4–S8): the tree of B's `main` must be identical to the tree of the
public part of A. For a projection of `app/`, `git rev-parse A:app` must equal
`git rev-parse B:` (same tree hash). A difference is a failure, even when the push succeeded.

| ID | Scenario | Pass criterion |
|---|---|---|
| S1 | Build the fixture | A has the fixture; B is empty |
| S2 | Initial projection A → B | B contains `app/` only; history kept or deliberately squashed; the tree check passes |
| S3 | Leak audit on a **fresh clone** of B | No `specs/` path, no private blob, no private text in messages, tags, branches or author emails; `gitleaks` finds nothing. **Blocking** |
| S4 | Incremental sync after new commits in A | The push to B is a fast-forward; nothing is duplicated |
| S5a | Squash merge in A: a topic branch with two commits is squash-merged into `main`, then synced | B receives **exactly one** new commit; the push is a fast-forward; the tree check passes |
| S5b | Cherry-pick in A: a commit from a side branch is cherry-picked onto `main`, then synced | B receives that change **once**; the push is a fast-forward; the tree check passes; a change already synced is not applied twice |
| S5c | Merge commit in A: a topic branch is merged with `--no-ff`, then synced | The push is a fast-forward; the tree check passes; no commit of the topic branch appears twice in B |
| S5d | Revert in A: a commit already synced is reverted with `git revert`, then synced | B receives the revert as a new commit; the push is a fast-forward; the tree check passes |
| S5e | Rewrite in A: an already-synced commit is changed by rebase or amend, then synced | The tool or procedure **detects** the rewrite and stops with a non-zero exit **before any push to B**; no automatic force-push; after the documented recovery, B's tree equals the projection of A (tree check) and the way B was changed (new commits or an explicit, announced history rewrite) is stated |
| S6 | Run the sync from a linked worktree of A | Same result as from the main checkout |
| S7 | Reverse flow: a commit made in B reaches A | The commit appears in A once, with its authorship, and `specs/` is untouched |
| S8 | Conflict: the same file changed in A and in B | The conflict is reported and can be resolved without losing either change |
| S9 | Failure and recovery: interrupted sync, lost or stale marker | A re-run from the recorded point ends in a correct state, with no force-push to B |
| S10 | Cost on a long history (thousands of commits) | Time is recorded; a clear slowdown is noted |
| S11 | Round trip A → B → A | No echo commit and no duplicate history after the cycle |

## Results matrix

Legend: ✔ passed, ✖ failed, ◐ partial (see the notes), – not tested yet.

| ID | Submodule | `git subtree` | `git-subrepo` | Josh | `git filter-repo` | Copybara |
|---|---|---|---|---|---|---|
| S1 | – | ◐ fixture v0 | – | ◐ fixture v0 | – | – |
| S2 | – | ✔ | – | ✔ | – | – |
| S3 | – | ◐ paths and blobs ✔, **message ✖** | – | ◐ paths and blobs ✔, **message ✖** | – | – |
| S4 | – | ✔ fast-forward | – | – (same SHA on repeat ✔) | – | – |
| S5a | – | ◐ one commit, fast-forward ✔; tree check not run | – | – | – | – |
| S5b | – | ◐ fast-forward ✔; tree check not run | – | – | – | – |
| S5c | – | – | – | – | – | – |
| S5d | – | – | – | – | – | – |
| S5e | – | – (first attempt invalid, to re-run) | – | ◐ rewrite changes the view, not a fast-forward ✔ observed; detection and recovery not tested | – | – |
| S6 | – | ◐ `split` ✔, push – | – | – | – | – |
| S7 | – | – | – | – | – | – |
| S8 | – | – | – | – | – | – |
| S9 | – | – | – | – | – | – |
| S10 | – | – | – | – | – | – |
| S11 | – | – | – | – | – | – |

Notes on the observed results:

- **Messages leak with both tools.** A mixed commit reaches B with its full message, including the
  private ticket reference. Only the content is filtered. This fails the blocking criterion of S3
  unless a message-rewriting step is added.
- **A history rewrite in A changes every later SHA** of the projection, so the old B is no longer
  an ancestor of the new projection. Josh showed it directly (view `a490fbb` became `b322d16`).
  For subtree the rebase case must be re-run, because the first attempt did not apply the rewrite.
- **Josh's two-way path** (S7, S8, S11) needs `josh-proxy`, a server, and has not been tested.

## References

- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
- [Git subtree](https://github.com/git/git/tree/master/contrib/subtree)
- [Josh (Just One Single History)](https://github.com/josh-project/josh)
- [Copybara](https://github.com/google/copybara)
