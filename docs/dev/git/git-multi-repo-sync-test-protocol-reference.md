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
criteria and a results matrix. Command sequences with their real output live in one reference page
per tool (a tutorial for submodules); the concepts live in the explanation page.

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
- tool versions recorded in each tool page (Git 2.56 for the runs so far; Josh
  `26.05.08` from nixpkgs, run with `nix shell nixpkgs#josh`).

## Fixture

| Element | Content |
|---|---|
| Paths | `app/` (public) and `specs/` (private) |
| Commits | one touching only `app/`; one touching only `specs/`; one **mixed** commit touching both, whose message names a private ticket; one adding a secret that a later commit removes |
| Metadata | a tag and a branch whose names are private; an author email that is not public |

> [!NOTE]
> All runs use **fixture v1** except submodules, which need a different shape (A mounts B), and the
> first `git subtree` runs on plain `split`, redone here on v1.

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

| ID | Submodule | `git subtree` | `git-subrepo` | Josh: `josh-filter` | Josh: `josh-proxy` | `git filter-repo` | Copybara |
|---|---|---|---|---|---|---|---|
| S1 | ◐ different shape: A mounts B | ✔ fixture v1 | ✔ v1 | ✔ v1 | ✔ same fixture | ✔ v1 | ✔ v1 |
| S2 | n/a no projection, B is the source | ✔ | ✔ tree check ignores `.gitrepo` | ✔ | ✔ view served | ✔ | ✔ |
| S3 | ✔ B knows nothing about A (by construction) | ✖ message, author email, secret in history | ✖ same three | ✖ same three | ✖ same three, plus every ref served | ✔ with path filter + mailmap + replace-text + message callback: 0 leaks | ◐ content, messages, author email and secret clean; `GitOrigin-RevId` labels expose private SHAs; committer email is the runner's |
| S4 | ✔ pointer bump commit in A | ✔ fast-forward | ✔ (+1 metadata commit in A per push) | ✔ | – | ✔ full re-run, same SHAs, fast-forward | ✔ 2.2 s |
| S5a | n/a | ✔ | ✔ | ✔ | – | ✔ | ✔ |
| S5b | n/a | ✔ | ✔ | ✔ | – | ✔ | ✔ |
| S5c | n/a | ✔ | ◐ topic commits not kept (+2, m1/m2 absent) | ✔ | – | ✔ | ◐ topic commits not kept (+2, m1/m2 absent) |
| S5d | n/a | ✔ | ✔ | ✔ | – | ✔ | ✔ |
| S5e | ◐ not reproduced: the local transport still served the old commit | ✔ detected by the tool: `fatal: branch 'pub' is not an ancestor`, exit 1, B untouched | ✔ detected: push exits 1 with recovery steps, B unchanged | ◐ Git refuses the push; Josh gives no warning (exit 0) | – | ◐ Git refuses the push; the tool detects nothing | ✖ **not detected**: exit 0, the whole rewritten history is re-exported onto B (5 duplicate commits) |
| S6 | ✔ needs `git submodule update --init` in each worktree (`submodule.recurse` does not do it; a `post-checkout` hook does) | ✔ | ✔ (tree not checked) | ✔ | – | ✔ runs on a fresh clone; the change syncs after merge | n/a reads the origin by URL |
| S7 | ✔ bump the pointer; the commit stays in B with its author | ◐ only with `--rejoin` (plain `split`: "refusing to merge unrelated histories") | ◐ works, but A gets one "git subrepo pull" commit by the puller: attribution lost | ✔ with `--reverse`, no server | ✔ | ◐ no native reverse; `git format-patch | git am --directory=app` keeps the author | ✔ `import` workflow started with `--last-rev` (not `--init-history`) |
| S8 | ◐ two diverging pointers: merge reports a conflict (exit 1), resolved by hand | ✔ conflict reported by `subtree pull`, both edits kept | ✔ documented workflow (temporary worktree, `git subrepo commit`), both kept | ◐ a naive `--reverse` **silently loses** A's commit; B-space merge + guard keeps both | ✔ stale push refused, conflict resolved by the customer | – | ✖ default: **silent overwrite** (last writer wins), exit 0. With `merge_import = True`: conflict markers committed on A's `main`, exit 0 |
| S9 | – | – | – | – | ◐ cache lost: same SHAs, push still works | ✔ stateless | ◐ label lost on the newest commit: next export still correct; `--last-rev` resumes |
| S10 | n/a pointer, constant cost | ◐ 192 s first run; 191 s again without `--rejoin`; 0.8 s again with it (A grows from 5000 to 8341 commits) | ✖ first push over 480 s, aborted (it uses `git filter-branch`) | ✔ 2.5 s cold, 0.05 s after 1 commit | – | ✔ 0.8 s for a full run (always full) | ◐ 112 s for 200 migrated commits (0.56 s each), 2.2 s incremental; 5000 commits not measured |
| S11 | ✔ no copy, no echo | ✔ with `--rejoin`: identical SHA | ✔ no new commit to push | ✔ identical SHA, no echo | ✔ identical SHA, no echo | ✖ the customer commit returns with a different SHA; plain push rejected | ✔ no echo commit in B (`export` exits 4 = nothing to do) |

Notes on the observed results:

- **Only two approaches pass the blocking S3 criterion**: `git filter-repo` (with a mailmap, a text
  replacement and a message callback) and Copybara (with `authoring`, `metadata.scrubber` and
  `core.replace`). Copybara still leaves its `GitOrigin-RevId` label, which names private SHAs. Josh,
  `git subtree` and `git-subrepo` filter file content only: a private ticket in a message, an internal
  author email and a secret committed and later removed reach B. Submodules pass by construction,
  because B never contains anything from A.
- **Two-way flow has a different hazard in each tool.** Josh `--reverse` silently drops A's unsynced
  commit when both sides changed. Copybara `import` silently overwrites it (or, with `merge_import`,
  commits conflict markers). `git subtree` needs `--rejoin`, which copies every `app/` commit into A
  a second time. `git-subrepo` loses the customer's attribution. `git filter-repo` cannot bring a
  commit back without it returning with a different SHA. Submodules avoid it all but A and B stay
  separate repositories.
- **History rewrites in A are detected by the tool only in `git subtree` and `git-subrepo`.** Josh and
  `git filter-repo` rely on Git refusing the non-fast-forward push. Copybara re-exported the rewritten
  history without a word.
- **Cost:** on 5000 commits Josh took 2.5 s and `git filter-repo` 0.8 s; `git subtree split` about
  190 s (0.8 s on later runs with `--rejoin`); `git-subrepo` did not finish its first push in 480 s;
  Copybara needs about 0.56 s per migrated commit.
- **`josh-proxy` is a server** and `--reverse` gives two-way flow without it; the proxy holds a full
  mirror of A, serves every ref and its authentication was not tested. It accepts only an HTTP(S)
  upstream.
- **Not reproduced:** the submodule pointer left dangling by a rewrite of B (the local transport still
  served the old commit, a hosting service would not), `git subtree split --rejoin` with a rewritten A
  beyond the "not an ancestor" error, and an interrupted sync in any tool.

## References

- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
- [Git subtree](https://github.com/git/git/tree/master/contrib/subtree)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
- [Git Multi-Repo Sync with josh-proxy (a server): Commands and Results](git-multi-repo-sync-josh-proxy-results-reference.md)
- [Git Multi-Repo Sync with git subtree: Commands and Results](git-multi-repo-sync-subtree-results-reference.md)
- [Git Multi-Repo Sync with git-subrepo: Commands and Results](git-multi-repo-sync-subrepo-results-reference.md)
- [Git Multi-Repo Sync with git filter-repo: Commands and Results](git-multi-repo-sync-filter-repo-results-reference.md)
- [Git Multi-Repo Sync with Copybara: Commands and Results](git-multi-repo-sync-copybara-results-reference.md)
- [Git Multi-Repo Sync with Git Submodules: A Hands-On Tutorial](git-multi-repo-sync-submodule-tutorial.md)
- [Josh (Just One Single History)](https://github.com/josh-project/josh)
- [Copybara](https://github.com/google/copybara)
