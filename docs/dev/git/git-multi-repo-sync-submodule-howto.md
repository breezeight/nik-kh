---
title: "How to Keep a Private Repo and a Public Repo Separate with Git Submodules"
description: "Tested command sequence for the shape where the private repository mounts the public one as a submodule, with the observed output for pointer bumps, worktrees, rewrites and conflicts."
abstract: "Step-by-step commands, run in a sandbox, for the A-mounts-B shape with Git submodules: nothing is copied, B knows nothing about A, customer commits stay in B and A only records a pointer, at the price of two separate repositories."
type: howto
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# How to Keep a Private Repo and a Public Repo Separate with Git Submodules

## 📘 Purpose & Scope

Commands, in order, for the other shape of the problem: the public repository **B** is the source of
truth for the code, and the private repository **A** holds the specifications and **mounts B** as a
submodule (`app/`). Nothing is copied or projected. The sandbox is in the
[josh-filter page](git-multi-repo-sync-josh-filter-howto.md); the scenarios are in
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md),
where S2 and S5a–d do not apply to this shape.

> [!IMPORTANT]
> A change that touches both the code and the specifications is **two commits in two repositories**,
> tied together only by the pointer. There is no atomic commit across them.

## Prerequisites

Git 2.56. The lab config allows the `file` protocol (`protocol.file.allow = always`), which Git needs for
local submodule URLs.

## 1. Mount B in A (S1, S3)

```bash
git init -q A && cd A && mkdir specs && echo SECRET-SPEC-1 > specs/spec.md
git add -A && git commit -qm "specs: add spec"
git submodule add ../B.git app && git commit -qm "mount B as app/"
git ls-tree HEAD app          # 160000 commit 99c57aa367…   <- a pointer, not files
```

A holds `.gitmodules` and the pointer. **B knows nothing about A:** a fresh clone of B had 0 mentions of
`specs`, `ADAIAD` or the secret. The leak surface of the other tools does not exist here (the reverse
shape, a public repo pointing at a private submodule, would expose the URL and the SHAs).

## 2. A change in B, including a customer's (S4, S7, S11)

```bash
git submodule update --remote app      # A now shows: M app
git add app && git commit -qm "bump app"
```

A gained **one** commit, the bump. The customer commit exists only in B, with its author intact
(`Customer Dev | customer: add feature`); A's own history has 0 customer commits. There is nothing to
echo back.

## 3. Linked worktree (S6)

A new worktree of A has an empty `app/` (`git submodule status` shows `-fb36296…`). Run
`git submodule update --init` in each worktree, after which `app/` has its files.

## 4. Two branches bump to different commits (S8)

```
hint: Recursive merging with submodules currently only supports trivial cases.
hint: Please manually handle the merging of each conflicted submodule.
```

The merge exits 1; resolve by choosing the commit inside `app/` and committing the pointer.

## 5. A rewrite of B (S5e), not reproduced

After force-pushing a rebased history of B, a fresh `git clone --recurse-submodules` of A still got the
files, because the local transport served the old, now unreachable commit. On a hosting service the
commit would disappear and old versions of A would fail to check out. This was **not reproduced**.

## References

- [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [How to Sync a Private Repo and a Public Repo with josh-filter (no server)](git-multi-repo-sync-josh-filter-howto.md)
