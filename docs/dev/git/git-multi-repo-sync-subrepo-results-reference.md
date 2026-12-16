---
title: "Git Multi-Repo Sync with git-subrepo: Commands and Results"
description: "Record of the commands run for syncing a directory of a private repository with a public one using git-subrepo, with the observed output, the conflict workflow and the failures."
abstract: "Reference: the commands run in a sandbox for git-subrepo: init and push, history operations, pull, the conflict workflow, rewrite detection, the metadata commit it adds to A on every sync, and why it was too slow on a long history."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with git-subrepo: Commands and Results

## 📘 Purpose & Scope

The commands that were run, in order, to keep a private repository **A** and a public repository **B** aligned with
[git-subrepo](https://github.com/ingydotnet/git-subrepo) `0.4.9`, and what each printed. Fixture and
sandbox: [josh-filter page](git-multi-repo-sync-josh-filter-results-reference.md). Scenarios:
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

> [!WARNING]
> Content-only filtering again: message, author email and the removed secret reach B. It also adds a
> commit to A on every sync, loses the customer's attribution on `pull`, and did not finish a first
> push on 5000 commits in 480 s.

## Prerequisites

`nix shell nixpkgs#git-subrepo` (0.4.9), Git 2.56, `gitleaks`, fixture v1.

## 1. Init and push (S2, S3)

```bash
git subrepo init app -r "$LAB/B.git" -b main    # creates AND commits app/.gitrepo in A
git subrepo push app                             # Subrepo 'app' pushed to '…B.git' (main).
```

`init` added the commit `git subrepo init --remote=… app` to A. B got 5 commits, files `config.env` and
`main.txt` (no `.gitrepo`). Tree check: compare `git ls-tree -r HEAD:app` without `.gitrepo` against B:
OK. Audit of a fresh clone of B: the ticket message, `nicola@internal.test` and the secret are present.

## 2. History operations and worktree (S4, S5, S6)

`git subrepo push app` after each change: new commit +1, squash +1, cherry-pick +1, revert +1 (tree OK),
push from a linked worktree +1. **A merge `--no-ff` gave +2 and the topic commits `app: m1` and
`app: m2` were not kept**: B got a flattened history. When there is nothing new for `app/` it says
`Subrepo 'app' has no new commits to push.`

> [!NOTE]
> Every `push` and `pull` adds a metadata commit to A (it updates `.gitrepo`). Do not look for a
> commit "before the last one" by position: a first attempt to revert `HEAD~1` reverted the metadata
> commit instead of the app change.

## 3. Reverse flow and round trip (S7, S11)

```bash
git subrepo pull app
```

The customer's change arrived as **one commit by whoever ran the pull** (`Lab User`); the body lists
only `merged: "<sha>"` and the upstream branch. The customer's name is not in A's log. Pushing again
said `no new commits to push`: no echo.

## 4. Conflict (S8)

`git subrepo pull app` stopped with `The "git merge" command failed … CONFLICT (content) in main.txt` and
a documented workflow: `cd .git/tmp/subrepo/app`, resolve, `git add`, `git commit`, back to A,
`git subrepo commit app`; or `git subrepo clean app` to abort. Until then `push` refuses:
`There are new changes upstream, you need to pull first.` After the workflow both edits were kept and a
push to B succeeded. A temporary worktree entry stayed listed afterwards.

## 5. A rewrite of synced history (S5e)

After `git rebase -f --root`, `git subrepo push app` exited 1 and printed how to recover (`set the subrepo
parent in 'app/.gitrepo' to '<sha>' and validate the subrepo by comparing with 'git subrepo branch
app'`). B was unchanged. The tool detects the rewrite.

## 6. Cost (S10)

On 5000 commits the first push did not finish in 480 s and was aborted. `git subrepo push` runs
`git filter-branch -f --prune-empty --tree-filter 'rm -f .gitrepo'`, which checks out every commit.
The aborted run left two `git subrepo` processes that had to be stopped by PID.

## References

- [git-subrepo](https://github.com/ingydotnet/git-subrepo)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
