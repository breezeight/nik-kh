---
title: "Git Multi-Repo Sync with git subtree: Commands and Results"
description: "Record of the commands run for projecting a directory of a private repository into a public one with git subtree split, and for two-way flow with --rejoin, with the observed output and failures."
abstract: "Reference: the commands run in a sandbox for git subtree: one-way projection, history operations, the --rejoin needed for two-way flow and the pollution it causes, rewrite detection, cost, and the leaks it does not stop."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with git subtree: Commands and Results

## 📘 Purpose & Scope

The commands that were run, in order, to keep a private repository **A** (`app/` and `specs/`) and a public repository
**B** (`app/` only) aligned with `git subtree`, and what each command printed. The fixture, the
sandbox and the audit commands are in
[Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md).
The scenarios are those of
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

> [!WARNING]
> `git subtree` filters **file content only**. On the fixture a private ticket in a commit message, an
> internal author email and a secret committed and later removed all reached B. Two-way flow needs
> `--rejoin`, which puts a second, synthetic copy of every `app/` commit into A.

## Prerequisites

Git 2.56, which includes `git subtree`; `gitleaks`; the sandbox and fixture v1 of the josh-filter page.

## 1. Project `app/` into B (S2, S3)

```bash
git subtree split --prefix=app -b pub
git init -q --bare "$LAB/B.git" && git push "$LAB/B.git" pub:main
git rev-parse HEAD:app                          # 023eba439a…
git -C "$LAB/B.git" rev-parse 'main^{tree}'     # 023eba439a…  -> identical
```

B has 5 commits against 6 in A (the `specs/`-only commit disappears). On a fresh clone of B: no
`specs/` path and no private blob, but the message `mixed: … (see ADAIAD-999)`, the email
`nicola@internal.test` and (`gitleaks`) the removed token are all there.

## 2. Incremental sync and history operations (S4, S5a–d, S6)

Run `git subtree split --prefix=app -b pub` again after each change and push `pub:main` without
force. The same input gives the same SHAs, so every push was a fast-forward and the tree check passed:

| Case | Result in B |
|---|---|
| New commit | +1 |
| Squash merge of a 2-commit topic | +1 |
| Cherry-pick | +1 |
| Merge `--no-ff` | +4, each topic commit once |
| Revert | +1 |
| Split run in a linked worktree | exit 0, +1 on push, same tree |

`-b pub` on an existing branch moves it only if the new result is a fast-forward (see section 5).

## 3. Two-way flow needs `--rejoin` (S7, S8, S11)

After a plain `split`, bringing a customer commit back fails:

```bash
git subtree pull --prefix=app "$LAB/B.git" main
# fatal: refusing to merge unrelated histories
```

The split history is not connected to A. Use `--rejoin` from the start:

```bash
git subtree split --prefix=app --rejoin -b pub      # adds a merge commit to A
git push "$LAB/B.git" pub:main
# customer commits in B, then in A:
git subtree pull --prefix=app "$LAB/B.git" main -m "subtree pull B"
```

Observed: the customer commit is in A with its author (`Customer Dev <dev@client.test>`), `app/cust.txt`
exists, `specs/` is untouched. Splitting A again gave **the same SHA as B's `main`** (`1e2c1fb`) and the
push said `Everything up-to-date`: no echo.

Conflict (S8): A and B edit line 1. `git subtree pull` stops with `CONFLICT (content): Merge conflict in
app/main.txt`; resolve, commit, split and push: B fast-forwards, both edits kept, tree check OK.

> [!CAUTION]
> **`--rejoin` pollutes A's history.** After two syncs A had 15 commits for 7 real ones; 6 subjects
> appear twice (`app: v3`, `app: v4`, …) and the first-parent log is interleaved with
> `Split 'app/' into commit '<sha>'`.

## 4. Cost (S10)

On 5000 commits: `git subtree split` about 190 s on **every** run without `--rejoin`; with `--rejoin`
192 s the first time and 0.8 s afterwards, while A grew from 5000 to 8341 commits.

## 5. A rewrite of synced history (S5e)

After `git rebase -f --root` in A, splitting into the existing branch is refused by the tool:

```
fatal: branch 'pub' is not an ancestor of commit 'a11afe0…'.      # exit 1, pub not moved
```

Splitting into a new branch works, but the plain push to B is refused as non-fast-forward and B stays
unchanged. This is the only place where the tool, not Git, detects the rewrite.

## References

- [git subtree](https://github.com/git/git/tree/master/contrib/subtree)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
