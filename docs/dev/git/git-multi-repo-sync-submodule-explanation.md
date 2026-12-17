---
title: "Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape"
description: "The practice we adopt when a private repository mounts a public one as a submodule: for each topic, the options we evaluated, why we discarded them, the decision, and the plan to implement it."
abstract: "Decision record for the A-mounts-B submodule shape: publishing with push.recurseSubmodules=on-demand, keeping app/ on the pointer with hooks instead of submodule.recurse, worktrees initialized by a hook with --reference, paired branches managed by our scripts, commit messages that carry B's history, closing a branch by merging B first, coordinated history rewrites, and versioned setup, with the implementation plan."
type: explanation
date: 2026-12-16 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape

## 📘 Purpose & Scope

This page records **how we work** with one of the shapes compared in
[Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md):
the public repository **B** holds the code and is the source of truth for it, and the private
repository **A** holds the specifications and **mounts B** as a submodule at `app/`.

A and B are **two remote repositories** on a hosting service such as GitHub or GitLab, possibly in
different organizations or on different services. Every developer works in a local clone of A, and
`app/` inside it is a local clone of B. "Remote" below always means the hosted repository; "pushed"
means present on it.

It is written like a set of architecture decision records. For each topic it gives:

- **Context**: what Git does and why it is a problem for us;
- **Options evaluated**, and why we discarded the ones we did not choose;
- **Decision**: what we do;
- **Consequences**: what the decision costs and what risk remains.

The last section, [Implementation plan](#implementation-plan), lists every script, hook and setting
the decisions require. This page is the specification for building them.

Every Git behaviour described here was observed in a sandbox with Git 2.56, where two local bare
repositories stand in for the two remotes. The behaviours below do not depend on the transport, except where the text says so. What was not reproduced is marked as such.

**Status:** accepted, 2026-12-17. The tooling in the implementation plan is not built yet.

## Context

### A pointer, not content

A submodule is an entry in A's tree with mode `160000` and type `commit`. It stores **one commit SHA
of B and nothing else**: no files, no history, no messages of B. A separate file,
`.gitmodules`, maps the path `app` to B's URL.

Two consequences follow, and they are the reason we chose this shape:

- **Nothing is copied or projected.** There is no sync job, no filter and no second copy of any
  commit. A customer's commit lives only in B, with its author and message unchanged; A gains one
  commit, the *bump*, that moves the pointer.
- **B knows nothing about A.** Information flows only from B into A, as a SHA. A fresh clone of B
  contains no path, text or URL of A. This is a property of the structure, not of a filter
  that could be misconfigured. **All our tooling therefore lives in A**; nothing is added to B.

The direction matters. A **private** parent mounting a **public** submodule is safe. A **public**
parent mounting a **private** submodule exposes the private URL and SHAs to everyone who reads the
parent, and its clones fail for anyone without access.

Which URL of B goes into `.gitmodules` is decided in [D1](#d1-mounting-b-an-absolute-https-url).

### Two repositories, two histories

Because A only points at B, **a change that touches both code and specifications is two commits in
two repositories**: one in B for the code, one in A for the specifications and the new pointer.
There is no atomic commit across them, no shared review and no single revert. The pointer is the only
link, and it is one-way.

A customer's change shows it. The customer's commit exists only in B; A gains a bump whose
only content is the new pointer:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1 initial"
  commit id: "B2 customer feature"
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 add spec"
  commit id: "A2 mount B as app/ · app → B1"
  commit id: "A3 bump · app → B2"
```

We work on code and specifications together, so most decisions below exist to make the two commits
behave as a pair: same branch name ([D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches)),
a commit in A for each change in B ([D6](#d6-recording-b-in-a-one-commit-per-change-with-bs-message)),
and a fixed closing order ([D7](#d7-closing-a-branch-merge-b-record-merge-a)).

### Three versions of `app/`

At any moment there are three different answers to "which commit of B is `app/`?":

| Version | Where it lives | How to see it |
|---|---|---|
| **Recorded** | The pointer in A's current commit | `git submodule status`, `git ls-tree HEAD app` |
| **Checked out** | The working directory `app/` | `git -C app log -1` |
| **Remote** | The tip of a branch of B on its remote | `git -C app log -1 origin/main` |

Most of the friction of submodules comes from these three drifting apart without anyone noticing:

- `git submodule update` makes *checked out* equal to *recorded*.
- `git submodule update --remote` makes *checked out* equal to *remote*, which A then records with a
  bump.
- When *checked out* differs from *recorded*, `git status` shows ` M app`, and
  `git diff --submodule` lists the commits between them. A `(rewind)` marker and `<` lines mean the
  checkout is **behind** the pointer.

Git treats a difference between checked out and recorded as an ordinary change to A's tree. It does
not know whether you moved `app/` on purpose or simply have not updated it.

### Why `app/` is on a detached HEAD

The pointer is a commit, not a branch. So when Git checks out `app/` at the recorded commit (on clone,
on `submodule update`, after every recursive pull or switch), it puts `app/` on a **detached HEAD**. This is correct from A's point of view: A asked for a commit, and it got exactly that
commit.

It becomes a problem the moment someone commits inside `app/`. A commit on a detached HEAD belongs to
no branch, so nothing will publish it by name. And the local `main` of `app/` was created at clone time
and is not moved by later updates, so it falls behind. [D2](#d2-publishing-order-b-before-a-with-on-demand)
and [D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches) both depend on this.

## Decisions at a glance

| # | Topic | Decision |
|---|---|---|
| [D1](#d1-mounting-b-an-absolute-https-url) | Mounting B | `.gitmodules` holds B's absolute HTTPS URL; developers may push over SSH with `pushInsteadOf` |
| [D2](#d2-publishing-order-b-before-a-with-on-demand) | Publishing | `push.recurseSubmodules=on-demand`: pushing A pushes B first |
| [D3](#d3-keeping-app-on-the-pointer-hooks-not-submodulerecurse) | Keeping `app/` on the pointer | Hooks run a safe update after checkout, merge and rebase; `submodule.recurse` stays off; `pre-commit` refuses a rewind |
| [D4](#d4-worktrees-initialized-by-a-hook-sharing-bs-objects) | Worktrees | `git worktree add`; `post-checkout` runs `git submodule update --init --reference` |
| [D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches) | Branches | Same branch name in A and B, created and switched by our scripts; no `propagateBranches` |
| [D6](#d6-recording-b-in-a-one-commit-per-change-with-bs-message) | Recording B in A | One commit in A for each change in B; `prepare-commit-msg` copies B's messages |
| [D7](#d7-closing-a-branch-merge-b-record-merge-a) | Closing a branch | Merge in B, record B's merge commit in A, then merge A; no squash or rebase merges in B |
| [D8](#d8-rewriting-history-coordinated-across-a-and-b) | Rewriting history | Allowed on any branch, by a script that rewrites B and A together; announced when several people commit on the branch |
| [D9](#d9-distributing-the-setup-versioned-hooks-and-a-setup-script) | Distribution | Hooks versioned in A, enabled with `core.hooksPath` by a setup script |

## D1. Mounting B: an absolute HTTPS URL

**Context.** `.gitmodules` is versioned in A and holds B's URL. Every clone of A, every worktree and
every CI job that initializes `app/` reads it. The URL is resolved by each of them, with their own
credentials, against B's remote. B is public, so reading it needs no credentials; writing to it does.
A and B may not live on the same host, in the same organization, or under paths that stay stable.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Relative URL (`../B.git`) | Resolves against A's own remote: works only while A and B sit side by side on the same host and namespace. A fork, mirror or move of A, or B in another organization, breaks it. It also makes the protocol depend on how each person cloned A |
| Absolute SSH URL (`git@host:org/B.git`) | Everyone who initializes `app/`, CI included, needs an SSH key on B's host, only to read a public repository |
| **Absolute HTTPS URL (`https://host/org/B.git`)** | **Chosen** |

**Decision.**

- `.gitmodules` holds B's absolute HTTPS URL.
- Developers who push over SSH keep the HTTPS URL and rewrite only pushes, in their own
  configuration: `git config --global url."git@host:".pushInsteadOf "https://host/"`. The setup
  script offers it ([D9](#d9-distributing-the-setup-versioned-hooks-and-a-setup-script)).

**Consequences.**

- Anyone with access to A, and any CI job, can initialize `app/` without credentials for B.
- If B moves, `.gitmodules` changes in a commit of A and every clone runs `git submodule sync`.
  Hosting services usually redirect the old URL for a while, but that is not something to rely on.
- The URL of B is visible to everyone who reads A. B is public, so nothing leaks.

## D2. Publishing order: B before A, with `on-demand`

**Context.** A pointer is only valid if the commit it names exists on B's remote. If A is published
pointing at a commit that exists only on a developer's machine, **every fresh clone of A fails** with
`not our ref` (exit 128) until that commit reaches B. By default, `git push` in A
checks nothing about `app/`: the push of A succeeds, B never receives the commit, and nobody sees an
error on the side that caused it.

In the example below, Alice committed a fix inside `app/` and pushed A only. This is what the two
remotes see: A2, crossed out below, records B2, which only Alice has. `local` is the `main` of `app/` in her clone, never pushed to B's remote.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B-remote"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1 customer feature"
  branch local
  commit id: "B2 fix from A" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A-remote"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 bump · app → B1"
  commit id: "A2 bump: fix from A · app → B2" type: REVERSE
```

**Options evaluated:**

| Option | What it does | Why discarded |
|---|---|---|
| Default (no setting) | Pushes A only | Publishes broken pointers silently |
| Manual order (push B, then A) | A habit or a script | Relies on memory; one forgotten push breaks every clone of A |
| `push.recurseSubmodules=check` | Refuses to push A while `app/` has unpushed commits | Safe, but every push of a paired change needs two commands |
| **`push.recurseSubmodules=on-demand`** | Pushes B first, then A; if B fails, A is not pushed | **Chosen** |

**Decision.** We set `push.recurseSubmodules=on-demand` in every clone of A.

### What `on-demand` actually pushes

`on-demand` does not push "whatever is checked out in `app/`". It pushes, inside `app/`, **the branch
with the same name as the branch being pushed in A**:

- `app/` on a branch with another name: Git pushes `app/`'s branch with A's name, which does not
  contain the new commit, so the push of A is refused (exit 128). Nothing is lost.
- `app/` on a detached HEAD: Git pushes the stale local branch of `app/`, B rejects it, and A is not
  pushed.

In the example below, `app/` is on `topic-z` while A is pushed from `main`. `on-demand` pushes `main`
of `app/`, which is already on B's remote; B2, the commit A records, is on `topic-z` and stays local:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1 fix 2"
  branch topic-z
  commit id: "B2 change on topic-z" type: HIGHLIGHT
```

**Consequences.**

- A broken publish becomes a loud refusal. Both failure modes are safe.
- `on-demand` works as intended only when A and `app/` are on branches with the same name. That is
  exactly what [D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches) guarantees,
  so the two decisions depend on each other.
- To verify during implementation: how `on-demand` pushes a **new** branch of `app/` that has no
  upstream yet (see [Implementation plan](#implementation-plan)).

## D3. Keeping `app/` on the pointer: hooks, not `submodule.recurse`

**Context.** Without further settings, `git pull` and `git switch` in A move the **recorded** pointer
but leave the **checked out** `app/` where it was. If the developer then commits with `git commit -a`
for an unrelated reason, that commit **records the stale checkout and silently undoes the colleague's
bump**. Bob's commit A3 below is about `specs/`, but it also records B1 again, undoing A2:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 bump: change by Bob · app → B1"
  commit id: "A2 bump: fix 3 by Alice · app → B2"
  commit id: "A3 specs: unrelated edit by Bob · app → B1" type: REVERSE
```

The obvious fix, `submodule.recurse=true`, makes pulls and switches update `app/` too. But
it has a cost we do not accept.

### What it costs: lost uncommitted edits

With `submodule.recurse`, a branch switch in A can **discard uncommitted edits in `app/` with exit
code 0**. Tracing with `GIT_TRACE=1` showed why. The switch runs two commands inside
`app/`:

1. a dry run, `git read-tree -n -m <old> <new>`, which refuses only if a modified file **differs
   between the two pointers**;
2. the real update, `git read-tree -u --reset <new>`, which rewrites **every** tracked file to the
   target commit.

An edited file that is identical in both pointers passes the check, and `--reset` overwrites it.

A later sandbox check compared it with the plain update, on the same edit:

| Sequence | Edit to a file **equal** in both pointers | Edit to a file that **differs** between them |
|---|---|---|
| `git -c submodule.recurse=true switch p2` | **Lost**, exit 0 | Switch refused |
| `git switch p2`, then `git submodule update` | **Kept**, `app/` moves to the new commit | Refused with "commit your changes or stash them", edit kept, exit 1 |

`git submodule update` uses an ordinary checkout inside `app/`, which never overwrites a local edit.
So the same goal, checked out equal to recorded, can be reached without the risk.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Default (update by hand) | The stale pointer trap: one forgotten `git submodule update` and `commit -a` undoes a bump |
| `submodule.recurse=true` | Loses uncommitted edits in `app/` silently; a rule ("keep `app/` clean before switching") relies on memory |
| `submodule.recurse=true` plus a wrapper that refuses when `app/` is dirty | Git has no `pre-checkout` hook, so the guard works only through the wrapper, never for a plain `git switch` |
| **Hooks that run `git submodule update` after every operation that moves the pointer** | **Chosen** |

**Decision.**

- `submodule.recurse` stays **off** (the setup script sets it to `false`, so a global setting cannot
  turn it on).
- Versioned hooks in A run the safe update after each operation that can move the pointer:
    - `post-checkout` (branch checkouts only, flag `1`): switch, checkout, new worktree;
    - `post-merge`: `git pull` with merge, `git merge`;
    - `post-rewrite` with argument `rebase`: `git pull --rebase`, `git rebase`.
- The update itself follows [D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches):
  if `app/` has a branch with A's name, the hook checks it out; otherwise it runs
  `git submodule update`. Both are ordinary checkouts and keep local edits.
- A `pre-commit` hook in A refuses a commit that **rewinds** `app/`, that is, records a commit of B that
  is an ancestor of the one recorded in `HEAD`. A deliberate rewind passes with
  `ALLOW_APP_REWIND=1 git commit …`.

**Consequences.**

- No uncommitted edit in `app/` is ever lost by a pull or a switch.
- If the update is refused because of a conflicting edit, the operation in A has already happened and
  `app/` stays behind. The hook prints the conflict and what to do; the `pre-commit` guard stops the
  stale checkout from being recorded in the meantime.
- Not covered by any hook: `git reset --hard` and `git restore` in A. They change the recorded commit
  without updating `app/`; the `pre-commit` guard still catches the rewind.
- On `push`, `submodule.recurse` would have implied `on-demand`. Since it is off,
  [D2](#d2-publishing-order-b-before-a-with-on-demand) sets `push.recurseSubmodules` explicitly.

## D4. Worktrees: initialized by a hook, sharing B's objects

**Context.** A linked worktree of A gets its own checkout of `app/`, and nothing initializes it:
`app/` is empty and `git submodule status` shows a leading `-`. Each worktree needs
`git submodule update --init`, which clones B again for that worktree, from B's remote and with B's
whole history.

`git cow`, the copy-on-write wrapper we use for worktrees elsewhere, does not help here: with a
submodule it prints `git-cow: submodules are not supported, using git worktree add` and creates a
plain worktree.

`git worktree add` runs `post-checkout` inside the new worktree, with the previous commit set to all
zeros (`0000…`) and flag `1`. Checked in a sandbox:

```text
post-checkout old=0000000000000000000000000000000000000000 new=5f59ec1… flag=1 pwd=…/w3
```

The hook can therefore tell a new worktree from an ordinary switch.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Initialize by hand in each worktree | Forgotten; an empty `app/` looks like deleted code to `git status` and to tools |
| `git cow add` | No copy-on-write with submodules; falls back to `git worktree add` anyway |
| `post-checkout` with a plain `git submodule update --init` | Downloads and stores B's whole history again for every worktree |
| `--reference … --dissociate` | Copies the objects, so it saves the download but not the disk space |
| **`post-checkout` with `git submodule update --init --reference <main>/.git/modules/app`** | **Chosen** |

**Decision.** We create worktrees with `git worktree add`. The `post-checkout` hook, when the previous
commit is all zeros, runs:

```bash
git submodule update --init --reference "$(git rev-parse --git-common-dir)/modules/app"
```

then checks out the branch with A's name in `app/` if it exists ([D5](#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches)).

**Consequences.**

- `app/` is ready in every new worktree, and B's history is borrowed from the main checkout through
  `objects/info/alternates`; only missing commits are fetched.
- The reference must be B's clone inside A (`.git/modules/app`), not A itself, or nothing is reused.
- Every worktree **depends** on the main checkout's `.git/modules/app`. Never prune or delete it while
  worktrees exist; `git gc` there is safe only if it does not drop objects the worktrees use.
- The files of `app/` are still a full copy per worktree; only the history is shared.
- The saving is in downloads and disk: without `--reference`, every worktree downloads and stores
  B's whole history from B's remote. It could not be measured in the sandbox, whose local remotes let
  Git hard-link objects in both variants; it is to be measured against the real remotes.

## D5. Paired branches: our own scripts, not `submodule.propagateBranches`

**Context.** We work on code and specifications together, on parallel branches that start from `main`
or from another feature branch. Each piece of work needs a branch in A and a branch in B **with the
same name**, so that commits go in tandem and [D2](#d2-publishing-order-b-before-a-with-on-demand)
pushes the right branch of B.

Git offers `submodule.propagateBranches` (experimental in Git 2.56), with limits that matter:

- it works only together with `submodule.recurse=true`, which [D3](#d3-keeping-app-on-the-pointer-hooks-not-submodulerecurse) rejects;
- only `git branch <name>` propagates; `git switch -c` and `git checkout -b` create the branch in A
  only;
- the branch in `app/` starts at the commit that A's current pointer records;
- only creation is supported: `git switch` in A does not check the branch out inside `app/`.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Detached HEAD in `app/`, commits made in a separate clone of B | Two places to work; `on-demand` cannot push detached commits |
| Branches created by hand in both repositories | Easy to forget one side or mistype the name; `on-demand` then refuses the push |
| `submodule.propagateBranches` | Experimental, requires `submodule.recurse`, covers creation only |
| **Our own commands and hooks** | **Chosen** |

**Decision.**

- A command creates a pair: `pair start <name> [--from <base>]` creates `<name>` in A from `<base>`
  (default: the current branch), and `<name>` in `app/` from the commit that `<base>` records. Both
  are pushed with upstream tracking.
- The `post-checkout` hook keeps the pair aligned on every switch in A: if `app/` has a branch with A's
  name, it checks that branch out; if not, it leaves `app/` detached at the recorded commit
  ([D3](#d3-keeping-app-on-the-pointer-hooks-not-submodulerecurse)).
- When the branch of `app/` is **ahead** of the recorded commit (work in B not yet recorded in A), the
  hook keeps it and prints a reminder to record it ([D6](#d6-recording-b-in-a-one-commit-per-change-with-bs-message)).
  When it is **behind** or has diverged, the hook leaves `app/` at the recorded commit, detached, and
  prints the difference.
- `pair status` shows, for the current pair, the three versions of `app/` and whether each side is
  pushed.

**Consequences.**

- One command per piece of work; switching in A brings `app/` along without the risks of
  `submodule.recurse`.
- The scripts are ours to maintain and test (see [Implementation plan](#implementation-plan)).
- Customers working directly on B are unaffected: their branches simply have no twin in A.

## D6. Recording B in A: one commit per change, with B's message

**Context.** Each commit of A can record a new commit of B. A recorded pointer says *which* commit
of B, not *what changed*; a reader of A's history sees `app → 9f8e7d6` and nothing else.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Record only at release of B | A's branches would not reflect the work in progress; specifications and code drift apart for weeks |
| Record once, when the branch is ready to merge | Between records, A's branch does not show which code its specifications describe, and a colleague who checks out A's branch gets old code |
| **Record with each change, with a generated message** | **Chosen** |

**Decision.**

- Every commit in `app/` that belongs to the work is recorded in A, on the branch with the same name,
  usually together with the matching change to the specifications.
- A `prepare-commit-msg` hook in A, when `app/` is staged with a new commit and the commit is not a
  merge or an amend, pre-fills the message:
    - the subject is the subject of B's newest commit;
    - a blank line follows for A's own lines;
    - a footer lists the range and B's commits.

```text
specs: add login rate limit

A: update spec 4.2 and acceptance tests

app: 1a2b3c4..9f8e7d6
  9f8e7d6 add login rate limit
  5c6d7e8 tests for rate limit
```

**Consequences.**

- `git log` in A tells the whole story without opening B.
- A has many more commits that touch `app/`. That is intended: each one is a reviewable pair.
- The footer repeats SHAs of B in A. B's SHAs are public, so nothing private leaks the other way.

## D7. Closing a branch: merge B, record, merge A

**Context.** When two branches of A move `app/` to different commits, merging them produces a
**conflict on the pointer** (`UU app`), not a merge of B's content. A stores one SHA
per commit; the only way to combine two commits of B is a third commit of B that contains both.

Git merges the pointer by itself only when one side **contains** the other: then it fast-forwards the
submodule. So a merge of A is clean when the commit recorded on the branch being merged already
contains the commit recorded on the target branch.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Merge A first, resolve the pointer conflict in the middle of A's merge | The real merge of code happens inside a conflicted merge of A, under pressure, and is reviewed nowhere |
| Pick one side's pointer, redo the other later | Loses work silently |
| Only `main` may move the pointer | Contradicts [D6](#d6-recording-b-in-a-one-commit-per-change-with-bs-message): feature branches record B with every change |
| **Merge in B first, record B's merge commit in A, then merge A** | **Chosen** |

**Decision.** A branch is closed into its starting branch in three steps, by `pair finish`:

1. **Merge in B.** Merge `<name>` into the starting branch of B (through a pull request in B), with a
   **merge commit**. Push B.
2. **Record in A.** On `<name>` in A, record B's merge commit in `app/` and commit
   ([D6](#d6-recording-b-in-a-one-commit-per-change-with-bs-message)).
3. **Merge A.** Merge `<name>` into the starting branch of A. The pointer fast-forwards, because B's
   merge commit contains what the starting branch records.

No squash merges and no rebase merges in B for paired branches: they create commits that do not
contain the branch's commits, so every commit of A's branch would point at commits that no branch of
B contains once the branch is deleted ([D8](#d8-rewriting-history-coordinated-across-a-and-b)).

The resulting history, B's merge highlighted in both repositories:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1"
  branch feature-x
  commit id: "B2 code change"
  checkout "B/main"
  merge feature-x id: "BM merge feature-x" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 · app → B1"
  branch feature-x
  commit id: "A2 specs + code · app → B2"
  commit id: "A3 record merge · app → BM"
  checkout "A/main"
  merge feature-x id: "AM merge feature-x · app → BM" type: HIGHLIGHT
```

The example below shows the case this order avoids, where the merge of B was made while A's merge was in
conflict. B2 and B3 were made on two branches, `pa` and `pb`, and A recorded each of them on its own
branch; BM, the merge of B, was made only to resolve A's conflict:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1 fix 4"
  branch pb
  checkout "B/main"
  commit id: "B2 change on pa"
  checkout pb
  commit id: "B3 change on pb"
  checkout "B/main"
  merge pb id: "BM merge pa and pb" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 · app → B1"
  branch pb
  checkout "A/main"
  commit id: "A2 bump on pa · app → B2"
  checkout pb
  commit id: "A3 bump on pb · app → B3"
  checkout "A/main"
  merge pb id: "AM merge pb · app → BM" type: HIGHLIGHT
```

**Consequences.**

- The code merge is reviewed in B, where the code is; A's merge only records it.
- If the starting branch of B moved after step 1 (another pair closed in between), step 3 conflicts on
  the pointer. `pair finish` checks this before merging A and, if needed, goes back to step 1 with
  the new tip.
- Two pull requests per piece of work, merged in a fixed order.

## D8. Rewriting history: coordinated across A and B

**Context.** Every commit of A points at a commit of B. If a branch of B is rewritten (rebase,
squash, force-push), the commits that A's history points at are no longer on any branch of B. On a
hosting service they eventually become unreachable, and **those commits of A fail to check out**.

An illustration (not taken from the sandbox): after the rebase, `A1` points at `B2`, which is left
on the `lost` line, a commit that no branch of B contains any more.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "B1"
  branch lost
  commit id: "B2 original" type: REVERSE
  checkout "B/main"
  commit id: "B2' rebased"
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 bump · app → B2"
  commit id: "A2 bump · app → B2'"
```

How long a remote keeps serving such a commit by its SHA depends on the hosting service and its
garbage collection; it is not something to rely on. This was **not reproduced**: the sandbox's local
remote still served the old commit after the force-push.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Never rewrite shared branches of B | Too strict for our workflow: we rebase and clean up paired branches |
| Rewrite only feature branches | Still leaves the same problem on the feature branch of A, whose commits record B |
| Allow rewrites, keep every old commit alive with tags in B | Tags are fetched by every clone of B and pile up with each rewrite; the pointers in A's branch still name the old commits |
| **Rewrite B and A together, with a script that remaps every pointer** | **Chosen** |

**Decision.** History may be rewritten on any branch, but only as a pair, by `pair rewrite`:

1. **Announce** when needed. If more than one person has commits on the branch, in A or in B, since it
   left its starting branch, the script stops until the rewrite has been announced to the team
   (`--announced`). Everyone else must stop pushing to the pair until step 6.
2. **Rewrite B.** The script runs the rebase inside `app/` itself and collects the map from old to new
   commits from the rebase's `post-rewrite` input. It sets `core.hooksPath` only for that command, so
   nothing is installed in B.
3. **Rewrite A.** The script rewrites A's branch with the same name, replacing every recorded commit
   of B with its new twin from the map. A commit of B that was squashed maps to the commit that
   contains it.
4. **Verify.** Every pointer in the rewritten branch of A must be contained in the rewritten branch of
   B. The script stops before pushing if one is not.
5. **Push** with `--force-with-lease`, B first, then A.
6. **Others reset** their local pair with `pair sync --reset <name>`.

For branches that A's tags or releases point into, such as `main`, the script also keeps the old
commits of B reachable under `refs/keep/<branch>/<date>` in B before it pushes, so old tags of A keep
working. Refs outside `refs/heads/` and `refs/tags/` are not fetched by a normal clone of B, but they
are visible to `git ls-remote`.

**Consequences.**

- Rebases and clean-ups stay possible without dangling pointers in A's branch.
- A rewrite of a shared branch is an event: announced, done by one person, followed by a reset for
  everyone.
- The map relies on the script running the rebase in B. A rewrite made by hand, or in B by a customer,
  cannot be remapped automatically; the verification in step 4 is then the only safety.

## D9. Distributing the setup: versioned hooks and a setup script

**Context.** None of the settings above travels with the repository. `.git/config` and `.git/hooks/`
are not versioned, so every clone of A starts with the unsafe defaults.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Document the settings and let everyone apply them | Every new clone starts unsafe until someone remembers |
| Hooks copied into `.git/hooks/` by a script | The copy goes stale when the hooks change |
| **Hooks versioned in A, `core.hooksPath` set by a setup script** | **Chosen** |

**Decision.** The hooks live in A under `.githooks/`. A setup script, run once per clone, sets:

| Setting | Value | Why |
|---|---|---|
| `url.<ssh>.pushInsteadOf` | optional, per developer | [D1](#d1-mounting-b-an-absolute-https-url): push to B over SSH while `.gitmodules` keeps HTTPS |
| `core.hooksPath` | `.githooks` | Enables the versioned hooks; relative, so it works in every worktree |
| `push.recurseSubmodules` | `on-demand` | [D2](#d2-publishing-order-b-before-a-with-on-demand) |
| `submodule.recurse` | `false` | [D3](#d3-keeping-app-on-the-pointer-hooks-not-submodulerecurse); overrides a global `true` |
| `diff.submodule` | `log` | Diffs of A list B's commits instead of two SHAs |
| `status.submoduleSummary` | `true` | `git status` shows how far `app/` is from the pointer |

It then initializes `app/` and checks out the branch with A's name in it, if one exists.

**Consequences.**

- A change to a hook reaches everyone with the next pull of A.
- The setup still has to be run once per clone. The hooks check that it was (for example, that
  `push.recurseSubmodules` is set) and print a warning if not.

## Implementation plan

Everything lives in A. Proposed layout: hooks in `.githooks/`, shared logic and commands in
`scripts/submodule/`.

| # | Item | Implements | Behaviour |
|---|---|---|---|
| 0 | `.gitmodules` | D1 | B's absolute HTTPS URL |
| 1 | `scripts/submodule/setup` | D1, D9 | Sets the configuration table of D9, offering `pushInsteadOf`; initializes `app/`; idempotent |
| 2 | `scripts/submodule/sync-app` | D3, D4, D5 | Shared by the hooks. New worktree: `update --init --reference`. Otherwise: if `app/` has a branch with A's name, check it out (ordinary checkout); else `git submodule update`. Reports ahead, behind and conflicts; never forces |
| 3 | `.githooks/post-checkout` | D3, D4 | Calls `sync-app` when flag is `1`; passes "new worktree" when the previous commit is all zeros |
| 4 | `.githooks/post-merge` | D3 | Calls `sync-app` |
| 5 | `.githooks/post-rewrite` | D3 | Calls `sync-app` when the argument is `rebase` |
| 6 | `.githooks/pre-commit` | D3 | Refuses a staged `app/` that is an ancestor of `HEAD`'s; bypass with `ALLOW_APP_REWIND=1`; warns if the setup was not run |
| 7 | `.githooks/prepare-commit-msg` | D6 | Pre-fills subject and `app: <old>..<new>` footer when `app/` is staged; skips merges, amends and messages given with `-m` |
| 8 | `scripts/submodule/pair` | D5, D7, D8 | Subcommands `start`, `status`, `finish`, `rewrite`, `sync --reset` |
| 9 | Hosting settings for B | D7 | Merge commits allowed for paired branches; squash and rebase merges disabled or avoided |

**Order:** 1 → 2 → 3, 4, 5 → 6 → 7 → `pair start` and `pair status` → `pair finish` → `pair rewrite`.
Each item is tested in a sandbox with two local bare repositories first, then against two test repositories on the real
hosting service, before the next one.

**To verify before or during implementation:**

- `on-demand` with a new branch of `app/` that has no upstream: is `push.autoSetupRemote` needed in
  `app/`, or must `pair start` push the branch first?
- Whether `git rebase` also triggers `post-checkout`, so `sync-app` may run twice (it must be
  idempotent anyway).
- How long B's hosting service keeps serving commits that no branch contains (the case
  the sandbox could not reproduce).
- Whether worktree tools we use (Orca, Claude Code, `git cow`) end up calling `git worktree add`, so
  the `post-checkout` hook runs for them too.

## References

- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [gitsubmodules](https://git-scm.com/docs/gitsubmodules)
- [githooks: `post-checkout`, `post-merge`, `post-rewrite`, `pre-commit`, `prepare-commit-msg`](https://git-scm.com/docs/githooks)
- [git-config: `submodule.recurse`, `submodule.propagateBranches`, `push.recurseSubmodules`](https://git-scm.com/docs/git-config)
