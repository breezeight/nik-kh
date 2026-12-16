---
title: "Git Multi-Repo Sync with git filter-repo: Commands and Results"
description: "Record of the commands run for producing a clean public repository from a private one with git filter-repo (path filter, mailmap, text replacement, message callback), re-run as a one-way sync, with its limits."
abstract: "Reference: the commands run in a sandbox for git filter-repo: the only tool here that removes messages, emails and secrets from history, deterministic re-runs as one-way sync, history operations, cost, and why a commit cannot come back without changing SHA."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with git filter-repo: Commands and Results

## 📘 Purpose & Scope

The commands that were run, in order, to build the public repository **B** from the private **A** with
[git filter-repo](https://github.com/newren/git-filter-repo) (2.47.0), and what each printed. It is a
history rewriter, not a sync tool, but because the same input gives the same output it can be re-run
as a **one-way** sync. Fixture and sandbox: [josh-filter page](git-multi-repo-sync-josh-filter-results-reference.md).
Scenarios: [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

## Prerequisites

`git filter-repo` (nixpkgs `git-filter-repo` 2.47.0), `gitleaks`, fixture v1. It must run on a **fresh
clone** and it removes the `origin` remote, so push to B by explicit path.

## 1. The projection (S2, S3)

```bash
printf 'Team <team@public.test> <nicola@internal.test>\nTeam <team@public.test> <dev@public.test>\n' > mailmap.txt
printf 'regex:ghp_[A-Za-z0-9]{36}==>REMOVED\n' > replace.txt
cat > cb.py <<'PY'
import re
m = message
if re.search(rb"spec|ADAIAD", m, re.I):
    return b"app: update\n"
return m
PY
git clone --no-local "$LAB/A" F1 && cd F1
git tag -d private-roadmap-2027
git filter-repo --path app/ --path-rename app/: --mailmap ../mailmap.txt \
  --replace-text ../replace.txt --message-callback "$(cat ../cb.py)"
git push "$LAB/B.git" main:main
```

Tree check OK (`023eba439a`); B has 5 of 6 commits. **Audit of a fresh clone: 0 `specs/` paths, 0 blobs, 0
private words in messages, one author email (`team@public.test`), 0 tags, `gitleaks`: no leaks found.**
The callback replaces the whole message when it mentions `spec` or `ADAIAD`, which is crude; a mixed
commit becomes `app: update`.

## 2. Re-run as a sync (S4, S5)

Running the same command on a new clone gave the **same SHA**, and after a new commit in A the new
projection was a fast-forward of the old B (+1). Squash, cherry-pick, `--no-ff` merge (+4, each topic
commit once) and revert all passed the tree check. Each run is a full rewrite.

## 3. Worktree (S6)

The tool needs a fresh clone, so it is never run inside A or one of its worktrees. A change made in a
worktree reached B once merged into A and projected from a new clone (+1, tree OK).

## 4. Reverse flow and round trip (S7, S11)

There is no reverse mode. A customer commit in B can be applied to A with
`git format-patch -1 --stdout | git am --directory=app` (author kept, `specs/` untouched). But
projecting A again **does not reproduce B's `main`**: the customer commit comes back with a different SHA
(`c0d824f` in B, `44bab82` in the new projection) and the plain push is rejected (`fetch first`). The
only ways forward are to force B, rewriting what customers cloned, or to stop re-projecting.

## 5. A rewrite of synced history (S5e) and cost (S10)

After `git rebase -f --root` the new projection is not a fast-forward; **Git** rejects the push and B
stays unchanged, the tool detects nothing. On 5000 commits a full run took **0.8 s** (0.7 s with the
path filter only), the fastest of all the tools.

## References

- [git-filter-repo](https://github.com/newren/git-filter-repo)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
