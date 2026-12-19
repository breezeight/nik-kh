---
title: "Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape"
description: "The practice we adopt when a private repository mounts a public one as a submodule: for each topic, the options we evaluated, why we discarded them, the decision, and the plan to implement it."
abstract: "Decision record for the A-mounts-B submodule shape: publishing with push.recurseSubmodules=on-demand, keeping app/ on the pointer with hooks instead of submodule.recurse, worktrees initialized by a hook with --reference, paired branches managed by our scripts, commit messages that carry app's history, closing a branch by merging app first, coordinated history rewrites, and versioned setup, with the implementation plan."
type: explanation
date: 2026-12-16 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape

## 📘 Purpose & Scope

This page records **how we work** with one of the shapes compared in
[Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md):
the public repository **app** holds the code and is the source of truth for it, and the private
repository **parent-repo** holds the specifications and **mounts app** as a submodule at `app/`.
The overview calls them **A** (parent-repo) and **B** (app). Here they are named by their role, and
their commits are labelled to match: P1, P2… in parent-repo, A1, A2… in app.

parent-repo and app are **two remote repositories** on a hosting service such as GitHub or GitLab, possibly in
different organizations or on different services. Every developer works in a local clone of parent-repo, and
`app/` inside it is a local clone of app. "Remote" below always means the hosted repository; "pushed"
means present on it.

**One submodule, at `app/`.** Every decision assumes that parent-repo has exactly one submodule, at the path
`app`, and the tooling hard-codes that path. Several submodules are out of scope: they would turn a
pair into a group, with one recorded commit, one consistency check and one merge per submodule. The
tooling checks the assumption and prints a warning when it does not hold
([Implementation plan](#implementation-plan), items 0 and 1).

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

A submodule is an entry in parent-repo's tree with mode `160000` and type `commit`. It stores **one commit SHA
of app and nothing else**: no files, no history, no messages of app. A separate file,
`.gitmodules`, maps the path `app` to app's URL.

Two consequences follow, and they are the reason we chose this shape:

- **Nothing is copied or projected.** There is no sync job, no filter and no second copy of any
  commit. A customer's commit lives only in app, with its author and message unchanged; parent-repo gains one
  commit, the *bump*, that moves the pointer.
- **app knows nothing about parent-repo.** Information flows only from app into parent-repo, as a SHA. A fresh clone of app
  contains no path, text or URL of parent-repo. This is a property of the structure, not of a filter
  that could be misconfigured. **All our tooling therefore lives in parent-repo**; nothing is added to app.

The direction matters. A **private** parent mounting a **public** submodule is safe. A **public**
parent mounting a **private** submodule exposes the private URL and SHAs to everyone who reads the
parent, and its clones fail for anyone without access.

### Two repositories, two histories

Because parent-repo only points at app, **a change that touches both code and specifications is two commits in
two repositories**: one in app for the code, one in parent-repo for the specifications and the new pointer.
There is no atomic commit across them, no shared review and no single revert. The pointer is the only
link, and it is one-way.

A customer's change shows it. The customer's commit exists only in app; parent-repo gains a bump whose
only content is the new pointer:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 initial"
  commit id: "A2 customer feature"
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 add spec"
  commit id: "P2 mount app as app/ · app → A1"
  commit id: "P3 bump · app → A2"
```

We work on code and specifications together, so most decisions below exist to make the two commits
behave as a pair: same branch name ([D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches)),
a commit in parent-repo for each change in app ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)),
and a fixed closing order ([D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo)).

### Three versions of `app/`

"Which commit of app is `app/`?" has three answers at any moment, and they can all be different. Take
this example: app's remote has three commits on `main`, parent-repo's current commit records A1, and Alice has
moved her `app/` to A2.

The example comes from this sequence:

```bash
# 1. app's remote has one commit on main, A1. Alice mounts app in parent-repo and pushes parent-repo.
git submodule add https://host/org/app.git app      # app/ is cloned at A1
git commit -m "P1 mount app as app/"                 # P1 records A1
git push

# 2. The app team pushes A2 and A3 to app's remote. parent-repo is not touched.

# 3. Alice fetches app inside app/ and moves app/ to A2, without committing in parent-repo.
git -C app fetch                                   # origin/main of app/ is now A3
git -C app checkout origin/main~1                  # app/ is on A2, detached
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1" tag: "recorded by parent-repo"
  commit id: "A2" tag: "checked out in app/"
  commit id: "A3" tag: "origin/main"
```

| Version | What it is | In the example |
|---|---|---|
| **Recorded** | The commit of app that parent-repo's current commit stores | A1 |
| **Checked out** | The commit of app that Alice's `app/` is on | A2 |
| **Remote** | The tip of `main` on app's remote, as of the last fetch | A3 |

How to see each one:

- **Recorded.** `git ls-tree` is a plumbing command that lists entries of a tree. Here it shows the
  entry `app` in the tree of parent-repo's `HEAD`: mode `160000`, type `commit`, and the SHA of app it records.

    ```text
    $ git ls-tree HEAD app
    160000 commit 92cfd966aa43e992a26e1a430014a1c304f8c470	app      # A1
    ```

- **Checked out.** `git -C app` runs the command inside `app/`, which is a clone of app; `log -1`
  shows the commit its `HEAD` is on.

    ```text
    $ git -C app log -1 --oneline
    8d55aaa A2
    ```

- **Remote.** The same command on `origin/main`, the remote-tracking branch of `app/`, shows the tip
  of app's `main` as of the last `git -C app fetch`. It does not contact the remote.

    ```text
    $ git -C app log -1 --oneline origin/main
    1924fcb A3
    ```

When checked out and recorded differ, parent-repo shows it like any other change:

```text
$ git status --short
 M app

$ git submodule status            # "+" means: checked out differs from recorded
+8d55aaaf5dd3… app (8d55aaa)      # the SHA shown is the checked-out one, A2

$ git diff --submodule            # from recorded to checked out
Submodule app 92cfd96..8d55aaa:
  > A2
```

`>` lines list commits that `app/` is **ahead** by. When `app/` is **behind** the recorded commit, for
example parent-repo records A3 and `app/` is still on A1, the same command prints `(rewind)` and `<` lines:

```text
Submodule app 1924fcb..92cfd96 (rewind):
  < A3
  < A2
```

Three commands bring two of the versions together. In the example:

| Command | Effect | Result in the example |
|---|---|---|
| `git submodule update` | Checked out ← recorded | `app/` goes back to A1; `git status` is clean |
| `git submodule update --remote` | Checked out ← remote | `app/` moves to A3; parent-repo shows ` M app` until it is committed |
| `git add app` and `git commit` | Recorded ← checked out | parent-repo's new commit records A2: a *bump* |

The last row is the dangerous one. Git cannot tell whether `app/` is on A2 because Alice moved it on
purpose or because she has not updated it yet. In the second case, any `git commit -a` records the
stale commit: if a colleague's commit of parent-repo recorded A3 and Alice's `app/` was still on A1, her
commit silently moves parent-repo back to A1. [D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse)
is about preventing exactly this.

### Why `app/` is on a detached HEAD

The pointer is a commit, not a branch. So when Git checks out `app/` at the recorded commit (on clone,
on `submodule update`, after every recursive pull or switch), it puts `app/` on a **detached HEAD**. This is correct from parent-repo's point of view: parent-repo asked for a commit, and it got exactly that
commit.

It becomes a problem the moment someone commits inside `app/`. A commit on a detached HEAD belongs to
no branch, so nothing will publish it by name. And the local `main` of `app/` was created at clone time
and is not moved by later updates, so it falls behind. [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand)
and [D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches) both depend on this.

## Decisions at a glance

| # | Topic | Decision |
|---|---|---|
| [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand) | Publishing | `push.recurseSubmodules=on-demand`: pushing parent-repo pushes app first |
| [D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse) | Keeping `app/` on the pointer | Hooks run a safe update after checkout, merge and rebase; `submodule.recurse` stays off; `pre-commit` refuses a rewind |
| [D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches) | Branches | Same plain name in parent-repo and app; a layer creates pairs, diagnoses names taken on one side, adopts branches of app, re-attaches `app/` after every operation, and blocks commits on a detached `app/` |
| [D4](#d4-worktrees-initialized-by-a-hook-sharing-apps-objects) | Worktrees | `git worktree add`; `post-checkout` runs `git submodule update --init --reference` |
| [D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message) | Recording app in parent-repo | One commit in parent-repo for each change in app; `prepare-commit-msg` copies app's messages |
| [D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo) | Closing a branch | Merge in app, record app's merge commit in parent-repo, then merge parent-repo, in both directions; `pair finish` is resumable; no squash or rebase merges in app |
| [D7](#d7-rewriting-history-coordinated-across-parent-repo-and-app) | Rewriting history | Allowed on any branch, by a script that rewrites app and parent-repo together; announced when several people commit on the branch |
| [D8](#d8-distributing-the-setup-versioned-hooks-and-a-setup-script) | Distribution | Hooks versioned in parent-repo, enabled with `core.hooksPath` by a setup script |

## D1. Publishing order: app before parent-repo, with `on-demand`

**Context.** A pointer is only valid if the commit it names exists on app's remote. If parent-repo is published
pointing at a commit that exists only on a developer's machine, **every fresh clone of parent-repo fails** with
`not our ref` (exit 128) until that commit reaches app. By default, `git push` in parent-repo
checks nothing about `app/`: the push of parent-repo succeeds, app never receives the commit, and nobody sees an
error on the side that caused it.

In the example below, Alice committed a fix inside `app/` and pushed parent-repo only. This is what the two
remotes see: P2, crossed out below, records A2, which only Alice has. `local` is the `main` of `app/` in her clone, never pushed to app's remote.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app-remote"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 customer feature"
  branch local
  commit id: "A2 fix from parent-repo" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo-remote"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 bump · app → A1"
  commit id: "P2 bump: fix from parent-repo · app → A2" type: REVERSE
```

**Options evaluated:**

| Option | What it does | Why discarded |
|---|---|---|
| Default (no setting) | Pushes parent-repo only | Publishes broken pointers silently |
| Manual order (push app, then parent-repo) | A habit or a script | Relies on memory; one forgotten push breaks every clone of parent-repo |
| `push.recurseSubmodules=check` | Refuses to push parent-repo while `app/` has unpushed commits | Safe, but every push of a paired change needs two commands |
| **`push.recurseSubmodules=on-demand`** | Pushes app first, then parent-repo; if app fails, parent-repo is not pushed | **Chosen** |

**Decision.** We set `push.recurseSubmodules=on-demand` in every clone of parent-repo.

### What `on-demand` actually pushes

`on-demand` does not push "whatever is checked out in `app/`". It pushes, inside `app/`, **the branch
with the same name as the branch being pushed in parent-repo**:

- `app/` on a branch with another name: Git pushes `app/`'s branch with parent-repo's name, which does not
  contain the new commit, so the push of parent-repo is refused (exit 128). Nothing is lost.
- `app/` on a detached HEAD: Git pushes the stale local branch of `app/`, app rejects it, and parent-repo is not
  pushed.

An example of the first case, step by step. Alice is on `main` in parent-repo, and `app/` is on `main` at A1,
which is already on app's remote. Then:

1. Inside `app/` she creates a branch `topic-z` and commits A2 on it.
2. In parent-repo she commits P2, which records A2.
3. She runs `git push` in parent-repo, from `main`.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 fix 2"
  branch topic-z
  commit id: "A2 change on topic-z" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 · app → A1"
  commit id: "P2 bump: z · app → A2" type: REVERSE
```

What the push does:

1. **Pushes app first, by name.** parent-repo is pushed from `main`, so `on-demand` runs the push of `main` inside
   `app/`. `main` of `app/` is still at A1, which app's remote already has: `Everything up-to-date`.
   A2 is on `topic-z`, which nobody asked to push, so it is not sent.
2. **Checks parent-repo's pointers.** Before pushing parent-repo, Git checks that every commit of app recorded by the commits
   being pushed is on app's remote. P2 records A2, and A2 is not there.
3. **Refuses parent-repo.** The push of parent-repo stops with exit code 128:

    ```text
    Pushing submodule 'app'
    Everything up-to-date
    The following submodule paths contain changes that can
    not be found on any remote:
      app
    fatal: Aborting.
    ```

So **A2 is not lost and not published**: it stays on `topic-z` in Alice's `app/`, P2 stays in her parent-repo,
and neither remote changes. To publish, A2 must reach app's remote first, either by moving it onto the
branch with parent-repo's name (`git -C app switch main` and `git -C app merge --ff-only topic-z`, then
`git push` again) or by pushing `topic-z` by hand (`git -C app push origin topic-z`).

**Consequences.**

- A broken publish becomes a loud refusal. Both failure modes are safe.
- `on-demand` works as intended only when parent-repo and `app/` are on branches with the same name. That is
  exactly what [D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches) guarantees,
  so the two decisions depend on each other.
- To verify during implementation: how `on-demand` pushes a **new** branch of `app/` that has no
  upstream yet (see [Implementation plan](#implementation-plan)).

## D2. Keeping `app/` on the pointer: hooks, not `submodule.recurse`

**Context.** Without further settings, `git pull` and `git switch` in parent-repo move the **recorded** pointer
but leave the **checked out** `app/` where it was. If the developer then commits with `git commit -a`
for an unrelated reason, that commit **records the stale checkout and silently undoes the colleague's
bump**. Bob's commit P3 below is about `specs/`, but it also records A1 again, undoing P2:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 bump: change by Bob · app → A1"
  commit id: "P2 bump: fix 3 by Alice · app → A2"
  commit id: "P3 specs: unrelated edit by Bob · app → A1" type: REVERSE
```

The obvious fix, `submodule.recurse=true`, makes pulls and switches update `app/` too. But
it has a cost we do not accept.

### What it costs: lost uncommitted edits

With `submodule.recurse`, a branch switch in parent-repo can **discard uncommitted edits in `app/` with exit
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
- Versioned hooks in parent-repo run the safe update after each operation that can move the pointer:
    - `post-checkout` (branch checkouts only, flag `1`): switch, checkout, new worktree;
    - `post-merge`: `git pull` with merge, `git merge`;
    - `post-rewrite` with argument `rebase`: `git pull --rebase`, `git rebase`.
- The update itself follows [D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches):
  if `app/` has a branch with parent-repo's name, the hook checks it out; otherwise it runs
  `git submodule update`. Both are ordinary checkouts and keep local edits.
- A `pre-commit` hook in parent-repo refuses a commit that **rewinds** `app/`, that is, records a commit of app that
  is an ancestor of the one recorded in `HEAD`. A deliberate rewind passes with
  `ALLOW_APP_REWIND=1 git commit …`.

**Consequences.**

- No uncommitted edit in `app/` is ever lost by a pull or a switch.
- If the update is refused because of a conflicting edit, the operation in parent-repo has already happened and
  `app/` stays behind. The hook prints the conflict and what to do; the `pre-commit` guard stops the
  stale checkout from being recorded in the meantime.
- Not covered by any hook: `git reset --hard` and `git restore` in parent-repo. They change the recorded commit
  without updating `app/`; the `pre-commit` guard still catches the rewind.
- On `push`, `submodule.recurse` would have implied `on-demand`. Since it is off,
  [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand) sets `push.recurseSubmodules` explicitly.

## D3. Paired branches, enforced: our own layer, not `submodule.propagateBranches`

**Context.** We work on code and specifications together, on parallel branches that start from `main`
or from another feature branch. Each piece of work needs a branch in parent-repo and a branch in app **with the
same name**, so that commits go in tandem and [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand)
pushes the right branch of app. The developer should feel they work on one branch.

Submodules are designed the other way: parent-repo records **a commit**, not a branch. Every operation that
checks out the recorded commit leaves `app/` on a detached HEAD: `clone --recurse-submodules`,
`git submodule update`, the initialization of a new worktree, `git submodule update --remote`, a
checkout of an old commit of parent-repo, `git bisect`. A pair created correctly does not stay a pair by itself.

Git offers `submodule.propagateBranches` (experimental in Git 2.56), with limits that matter:

- it works only together with `submodule.recurse=true`, which [D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse) rejects;
- only `git branch <feature-branch>` propagates; `git switch -c` and `git checkout -b` create the branch in parent-repo
  only;
- the branch in `app/` starts at the commit that parent-repo's current pointer records;
- only creation is supported: `git switch` in parent-repo does not check the branch out inside `app/`.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Detached HEAD in `app/`, commits made in a separate clone of app | Two places to work; `on-demand` cannot push detached commits |
| Branches created by hand in both repositories | Easy to forget one side or mistype the name; `on-demand` then refuses the push |
| `submodule.propagateBranches` | Experimental, requires `submodule.recurse`, covers creation only |
| Our own commands that create pairs, without enforcement | The pair breaks at the first `submodule update` or pull, and commits land on a detached HEAD |
| **A layer that creates pairs, keeps them, and refuses what breaks them** | **Chosen** |

**Decision.** The layer keeps every pair in one of two states:

> - **Paired** (always enforced): `app/` is on the branch with the same name as parent-repo's branch, and that
>   branch contains the commit of app that parent-repo records. The commits between them are work in app not yet
>   recorded in parent-repo.
> - **Aligned** (required at specific moments): additionally, the tip of that branch **is** the commit
>   parent-repo records.

Paired but not aligned is the normal state while working: it lasts from a commit in `app/` to the
commit in parent-repo that records it ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)), or
from a colleague's push of app to the push of parent-repo that records it. So the hooks never move `app/` back to
the recorded commit; they print a reminder to record. Aligned is required where a commit of app that parent-repo
does not record would be carried along or left behind:

- `pair start`: the base pair must be aligned (check 5 of the
  [consistent base pair](#level-1-create-pair-start-feature-branch-from-base-branch));
- `pair finish`: the branch must be aligned in `app/` and on both remotes before app is merged
  ([D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo));
- `pair status` reports which of the two states the pair is in, and how many commits of app are not
  recorded yet.

A detached `app/` is a transient state that the layer repairs, never a way of working. Paired branches
use **plain names, with no prefix**: the same name in parent-repo and app. The layer works at four levels, all
built on one shared **consistency check** that compares parent-repo's branch, the commit it records, and the
branch and remote of `app/`.

### Level 1. Create: `pair start <feature-branch> [--from <base-branch>]`

- **Name check.** The script looks for `<feature-branch>` on both remotes and in both local clones:

    | In parent-repo | In app | Meaning | `pair start` |
    |---|---|---|---|
    | no | no | Free name | Creates both branches and **pushes both at once**, which reserves the name on both remotes |
    | yes | yes | An existing pair | Stops and suggests switching to it |
    | no | yes | A customer's branch, a half-created pair, a branch made by hand in `app/`, or a finished pair's leftover | Stops, diagnoses the cause, and suggests the matching fix; creates nothing ([name taken on one side](#name-taken-on-one-side-only)) |
    | yes | no | A branch made by hand in parent-repo, a half-closed pair, a deleted branch of app, or a failed push | Stops, diagnoses the cause, and suggests the matching fix; creates nothing ([name taken on one side](#name-taken-on-one-side-only)) |

- **Consistent base pair.** Before creating anything, `pair start` fetches in parent-repo and in `app/`, then
  reads **AX**, the commit of app that parent-repo's `<base-branch>` records (`git rev-parse <base-branch>:app`). The base pair
  is **consistent** when all five checks pass. They run in this order, so each message names the
  first thing that is wrong:

    | # | Check | Applies to | Passes when | Command | Examples |
    |---|---|---|---|---|---|
    | 1 | **Clean** | parent-repo and `app/` | No uncommitted changes, so no edit is carried into the new branch. Where `app/` is checked out is not an edit: checks 4 and 5 judge it | parent-repo: `git status --porcelain --ignore-submodules=all` prints nothing and `git diff --cached --quiet -- app` succeeds (no staged pointer change); `app/`: `git -C app status --porcelain` prints nothing | [E12](#e12-uncommitted-edits) |
    | 2 | **parent-repo matches its remote** | parent-repo | parent-repo's `<base-branch>` is equal to parent-repo's `origin/<base-branch>` | `git rev-parse <base-branch>` = `git rev-parse origin/<base-branch>` | [E3](#e3-parent-repos-base-branch-behind-its-remote), [E4](#e4-parent-repos-base-branch-ahead-of-its-remote) |
    | 3 | **AX on app's remote** | app | AX is app's `origin/<base-branch>` or an ancestor of it | `git -C app merge-base --is-ancestor AX origin/<base-branch>` | [E10](#e10-recorded-commit-not-on-apps-remote), [E11](#e11-recorded-commit-on-another-branch-of-app) |
    | 4 | **Attached** | parent-repo and `app/` | `HEAD` is the branch `<base-branch>` itself: not **detached** (pointing at a commit with no branch, as after `git submodule update`), and not **another branch** | `git symbolic-ref --short HEAD` prints `<base-branch>` | [E6](#e6-app-detached-at-the-recorded-commit), [E13](#e13-app-on-another-branch), [E14](#e14-app-detached-elsewhere) |
    | 5 | **Aligned** | `app/` | `app/`'s local `<base-branch>` is at AX, not just containing it | `git -C app rev-parse <base-branch>` = AX | [E5](#e5-apps-base-branch-behind-the-recorded-commit), [E7](#e7-commits-in-app-not-recorded-in-parent-repo), [E8](#e8-apps-base-branch-diverged), [E9](#e9-apps-base-branch-ahead-on-apps-remote) |

    In short: consistent means **aligned**, with **both sides matching their remotes** (checks 2 and 3),
    starting from a clean, attached checkout. `pair start` reads the base from the current checkout,
    which is why it must be attached. `app/` is switched to `<base-branch>` automatically
    when no commit would be left behind: from another branch, whose commits stay on it (E13), or
    when detached at a commit a branch contains (E6, first case of E14). Check 3 is only as fresh as the last fetch, which is why `pair start` always fetches
    first.

- **Outcomes.** A state that is not consistent is either repaired, with a fast-forward or a switch
  and nothing else, or refused with a message that names the failed check, prints the command that proved it with its
  output (as `$ <command>` followed by the output, indented), and suggests the fix. The developer can
  check the claim, and run the same command again after fixing.
  A repair always targets AX, never `origin/<base-branch>`: moving to a newer commit of app is a decision,
  not a repair. Every decision is asked for before anything is created
  ([decide before creating](#name-taken-on-one-side-only)).

    | Outcome | `pair start` | Examples |
    |---|---|---|
    | Consistent | Creates the pair at AX. If `origin/<base-branch>` is ahead of AX, prints a suggestion to start from the newer commit; does not act on it | [E1](#e1-everything-at-a2), [E2](#e2-apps-remote-is-ahead) |
    | Repairable | Fast-forwards parent-repo's `<base-branch>`, fast-forwards `app/`'s `<base-branch>` to AX, or switches `app/` to `<base-branch>`; then checks again | [E3](#e3-parent-repos-base-branch-behind-its-remote), [E5](#e5-apps-base-branch-behind-the-recorded-commit), [E6](#e6-app-detached-at-the-recorded-commit), [E13](#e13-app-on-another-branch), [E14](#e14-app-detached-elsewhere) |
    | Refused | Stops, names the failed check, prints the command that proved it, suggests the fix | [E4](#e4-parent-repos-base-branch-ahead-of-its-remote), [E7](#e7-commits-in-app-not-recorded-in-parent-repo), [E8](#e8-apps-base-branch-diverged), [E9](#e9-apps-base-branch-ahead-on-apps-remote), [E10](#e10-recorded-commit-not-on-apps-remote), [E11](#e11-recorded-commit-on-another-branch-of-app), [E12](#e12-uncommitted-edits), [E14](#e14-app-detached-elsewhere) |

- **Creation.** `<feature-branch>` is created in parent-repo at `<base-branch>`, and in `app/` at AX. app's branch is pushed
  first, then parent-repo's, both with upstream tracking. `--dry-run` runs the checks and prints the plan
  without changing anything.

#### Consistent base pair, by example

In every example Alice is on `<base-branch>` in parent-repo and runs `pair start login-limit --from <base-branch>`. Unless
stated otherwise, app's remote `<base-branch>` is `A1 ─ A2 ─ A3`. The graphs show the history of app as `app/`
sees it after the fetch:

- `recorded` is the commit parent-repo's `<base-branch>` records (AX);
- `base` is the local `<base-branch>` branch in `app/` (diagrams cannot show angle brackets);
- `origin/base` is app's remote `<base-branch>`;
- `HEAD` is where `app/` is.

The messages are what `pair start` is meant to print; the script is not built yet.

##### Consistent

###### E1. Everything at A2

parent-repo's `<base-branch>` records A2; `app/` is on `<base-branch>` at A2; app's remote `<base-branch>` is at A2.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded · base · origin/base · HEAD"
```

All five checks pass. `login-limit` is created at parent-repo's `<base-branch>` in parent-repo and at A2 in `app/`; both are
pushed, app first.

###### E2. app's remote is ahead

As in E1, but someone pushed A3 to app's remote `<base-branch>` and nobody has recorded it in parent-repo yet.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded · base · HEAD"
  commit id: "A3" tag: "origin/base"
```

Still consistent: A2 is an ancestor of A3 (check 3, AX on app's remote). The pair is created at A2, then `pair start`
prints a suggestion and does nothing else:

```text
login-limit created at A2, the commit parent-repo's <base-branch> records.
app's origin/<base-branch> is 1 commit ahead:
  A3 <subject>
To start from A3, record it as the first commit of login-limit in parent-repo:
  git -C app merge --ff-only origin/<base-branch>
  git add app && git commit
```

The commit in parent-repo gets the message of [D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message).

##### Check 2: parent-repo matches its remote

###### E3. parent-repo's `<base-branch>` behind its remote

Bob recorded A2 in parent-repo and pushed P2. Alice's `<base-branch>` in parent-repo is still at P1, which records A1.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 · app → A1" tag: "base"
  commit id: "P2 · app → A2" tag: "origin/base"
```

Without the fetch, AX would be A1, an out-of-date commit. Repairable: `pair start` fast-forwards parent-repo's
`<base-branch>` to P2 (`git merge --ff-only origin/<base-branch>`), the hooks of
[D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse) bring `app/` along, and the checks run
again with AX = A2.

###### E4. parent-repo's `<base-branch>` ahead of its remote

Alice has P2 on parent-repo's `<base-branch>`, not pushed. The same applies when parent-repo's `<base-branch>` and its remote have
diverged.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 · app → A1" tag: "origin/base"
  commit id: "P2 · app → A2" tag: "base" type: HIGHLIGHT
```

The new branch would start from a commit that nobody else has. Refused:

```text
parent-repo's <base-branch> has 1 commit not on parent-repo's remote:
  $ git log --oneline origin/<base-branch>..<base-branch>
  P2 <subject>
Push it (app is pushed first, by on-demand) or reconcile <base-branch> with origin/<base-branch>, then run pair start again.
```

##### Check 5: aligned, `app/`'s `<base-branch>` is at AX

###### E5. `app/`'s `<base-branch>` behind the recorded commit

parent-repo's `<base-branch>` records A2. Alice's `app/` is on `<base-branch>` at A1, for example because she pulled parent-repo
without the hooks.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1" tag: "base · HEAD"
  commit id: "A2" tag: "recorded"
  commit id: "A3" tag: "origin/base"
```

Repairable: `git -C app merge --ff-only A2`. The target is A2, the recorded commit, not A3.

```text
app/: <base-branch> fast-forwarded A1 → A2 (recorded by parent-repo's <base-branch>)
```

###### E6. `app/` detached at the recorded commit

The normal state after `git clone --recurse-submodules` or `git submodule update`. parent-repo's `<base-branch>`
records A2; `app/` is detached at A2; its local `<base-branch>` was created at clone time and is still at A1.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1" tag: "base"
  commit id: "A2" tag: "recorded · HEAD (detached)"
  commit id: "A3" tag: "origin/base"
```

Repairable: `git -C app switch <base-branch>` and `git -C app merge --ff-only A2`.

```text
app/: detached at A2 (recorded by parent-repo's <base-branch>); <base-branch> fast-forwarded A1 → A2 and checked out
```

###### E7. Commits in `app/` not recorded in parent-repo

parent-repo's `<base-branch>` records A2. Alice committed A4 on `<base-branch>` in `app/`, and never recorded it in parent-repo or
pushed it.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded · origin/base"
  commit id: "A4 unpushed" tag: "base · HEAD" type: HIGHLIGHT
```

Starting `login-limit` here would carry A4 into the new work without anyone deciding it. Refused; the
fix is to record the work, not to drop it:

```text
app/: <base-branch> has 1 commit that parent-repo's <base-branch> does not record:
  $ git -C app log --oneline A2..<base-branch>
  A4 <subject>
Record it in parent-repo's <base-branch> and push (A4 is pushed first, by on-demand), then run pair start again.
```

After that, parent-repo records A4, `app/`'s `<base-branch>` is at A4, and app's remote `<base-branch>` is at A4: consistent.
If the team does not commit directly on `<base-branch>`, the alternative is to start a pair from here and
record A4 as its first commit; `pair start` only suggests either.

###### E8. `app/`'s `<base-branch>` diverged

parent-repo's `<base-branch>` records A2, which Bob pushed. Alice committed A4 on top of A1 without pushing, so neither
contains the other.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "origin/base"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  branch base
  commit id: "A4 unpushed" tag: "HEAD" type: HIGHLIGHT
  checkout "origin/base"
  commit id: "A2" tag: "recorded"
```

No fast-forward reconciles them. Refused, with the merge as the suggested fix:

```text
app/: <base-branch> does not contain A2, the commit parent-repo's <base-branch> records.
<base-branch> and origin/<base-branch> have diverged (< only in <base-branch>, > only in origin/<base-branch>):
  $ git -C app log --oneline --left-right <base-branch>...origin/<base-branch>
  < A4 <subject>
  > A2 <subject>
Merge origin/<base-branch> into <base-branch> in app/ (or rebase A4 onto it: A4 was never pushed),
record the result in parent-repo's <base-branch>, push, then run pair start again.
```

The merge creates A5; recorded in parent-repo and pushed, it makes parent-repo, `app/` and app's remote agree on A5.

###### E9. `app/`'s `<base-branch>` ahead, on app's remote

parent-repo's `<base-branch>` records A2. Alice's `app/` is on `<base-branch>` at A3, which is also app's remote `<base-branch>`: the
commits are not hers, they are simply not recorded in parent-repo yet.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded"
  commit id: "A3" tag: "base · origin/base · HEAD"
```

Consistent from app's point of view, but check 5 (aligned) fails, and moving `<base-branch>` back to A2 would be a
rewind. Refused, with one suggestion:

```text
app/: <base-branch> is at A3, 1 commit ahead of A2, the commit parent-repo's <base-branch> records,
and already on app's remote:
  $ git -C app log --oneline A2..<base-branch>
  A3 <subject>
  $ git -C app branch -r --contains A3
  origin/<base-branch>
Record A3 in parent-repo's <base-branch> first, then run pair start again.
```

##### Check 3: AX on app's remote

For E10 and E11, `git -C app branch -r --contains AX` tells the cases apart: it lists another remote
branch in E11, and nothing in E10.

###### E10. Recorded commit not on app's remote

parent-repo's `<base-branch>` records A2, but after the fetch no branch or tag of app's remote contains it.
Alice's `app/` has never seen A2.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1" tag: "base · origin/base · HEAD"
  branch elsewhere
  commit id: "A2 (on no branch of app's remote)" tag: "recorded" type: REVERSE
```

Git sees only the symptom. Several causes lead to it, and they look the same from Alice's clone:

| Cause | How A2 ends up on no branch |
|---|---|
| Never pushed | A2 was recorded and parent-repo pushed with `--no-verify`, or before the hooks existed; A2 is only in the recorder's clone |
| Squash or rebase merge in app | The merge creates new commits; once the feature branch is deleted, A2 is on no branch. [D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo) forbids it, but the hosting service may still allow it |
| Rebase or amend, then force-push | The branch of app that held A2 was rewritten after A2 was recorded |
| Branch deleted without merging | A2 was only on that branch |
| app's `<base-branch>` rewritten | A force-push or a [`pair rewrite`](#d7-rewriting-history-coordinated-across-parent-repo-and-app) replaced A2 with new commits |

Refused. `pair start` only states the symptom and leaves the investigation to
[`pair doctor`](#pair-doctor-diagnosing-recorded-commits-missing-from-app), because the same problem appears
in other commands too:

```text
A2, recorded by parent-repo's <base-branch>, is not on any branch or tag of app's remote:
the fetch did not bring it.
  $ git -C app cat-file -t A2
  fatal: git cat-file: could not get object info
Possible causes: never pushed, squash or rebase merge, force-push, or a deleted branch.
Run: pair doctor <base-branch>   (which cause it is, and what replaced A2)
```

###### E11. Recorded commit on another branch of app

parent-repo's `<base-branch>` records A2, which is on app's remote only in `topic-z`. Someone recorded A2 in parent-repo's `<base-branch>`
while `app/` was on `topic-z` (with the override, or before the hooks), or merged parent-repo's branch into
`<base-branch>` without merging app's first ([D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo)).

```mermaid
---
config:
  gitGraph:
    mainBranchName: "base"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  branch topic-z
  commit id: "A2" tag: "recorded · origin/topic-z"
  checkout base
  commit id: "A3" tag: "origin/base · HEAD"
```

parent-repo's `<base-branch>` records code that never reached app's `<base-branch>`. Refused. Telling E11 from
E10 already took `git -C app branch -r --contains A2`, and the rest of the diagnosis is local after the
fetch, so `pair start` gives it in full, without sending you to `pair doctor`:

| Information | Command |
|---|---|
| Who recorded A2, and when | `git log -1 --format='%h %an %ad' <base-branch> -- app` |
| The previous pointer, as a fallback | `git log -p -2 <base-branch> -- app` |
| How far `topic-z` is from `<base-branch>`, and its last activity | `git -C app rev-list --count origin/<base-branch>..origin/topic-z`, `git -C app log -1 --format=%ad origin/topic-z` |
| Whether `topic-z` is a running pair | `git rev-parse --verify origin/topic-z` in parent-repo |

Whether `topic-z` is finished is a question no tool can answer, so the message gives the facts and
both fixes:

```text
A2, recorded by parent-repo's <base-branch>, is not on app's origin/<base-branch>; it is on origin/topic-z.
  $ git -C app branch -r --contains A2
  origin/topic-z
Recorded by Bob on 2026-12-10 (P7).
topic-z: 3 commits ahead of <base-branch>, last commit 2026-12-09, paired in parent-repo.
If topic-z is finished: merge it into <base-branch> in app, record the merge commit in parent-repo's <base-branch>, push.
If it is still in progress: record A1, the previous pointer, in parent-repo's <base-branch>, push.
Then run pair start again.
```

###### E12. Uncommitted edits

The history is as in E1, but the working directory of `app/` is not clean: `src/login.js` is edited.
Creating a branch would carry the edit into `login-limit` without anyone deciding it. Refused:

```text
app/ has uncommitted changes:
  $ git -C app status --porcelain
   M src/login.js
Commit, stash (git -C app stash) or discard them, then run pair start again.
```

The same applies to uncommitted changes in parent-repo.

In parent-repo, `app/` checked out at a commit other than AX also shows up in `git status`, as
`modified: app (new commits)`. That is not an edit, so check 1 ignores it
(`--ignore-submodules=all`) and leaves it to checks 4 and 5, which name the real cause (E5, E7–E9,
E13, E14). Only a pointer change someone staged with `git add app` counts as uncommitted, and is
refused here.

###### E13. `app/` on another branch

parent-repo's `<base-branch>` records A2; Alice left `app/` on `topic-z`, an older piece of work.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "base"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded · base · origin/base"
  branch topic-z
  commit id: "A7" tag: "HEAD"
```

Repairable. Nothing can be lost: check 1 has already passed, so there are no uncommitted edits, and
the commits of `topic-z` stay on `topic-z`, pushed or not. Running `pair start` means "new work from
`<base-branch>`", so `pair start` switches `app/` to `<base-branch>`, then goes on with the checks. It
says so, and mentions unpushed commits so they are not forgotten:

```text
app/ was on topic-z; switched to <base-branch>. topic-z is unchanged (1 commit not pushed).
```

###### E14. `app/` detached elsewhere

parent-repo's `<base-branch>` records A2, and `app/` is detached at another commit. Two cases:

- **Detached at a commit that a branch contains**, for example A1 after inspecting an old commit of
  parent-repo. Repairable: `pair start` switches `app/` to `<base-branch>`, and the checks go on as in E5.
- **Detached at a commit that no branch contains**, for example A8 made with the override.
  Switching would leave A8 reachable only from the reflog. Refused:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "base"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  commit id: "A2" tag: "recorded · base · origin/base"
  branch detached
  commit id: "A8 on no branch" tag: "HEAD (detached)" type: HIGHLIGHT
```

```text
app/ is detached at A8, which no branch or tag contains:
  $ git -C app for-each-ref --contains A8 refs/heads refs/remotes refs/tags
  (no output)
Either:
  keep A8:    git -C app branch <new-branch>
  discard A8: git -C app switch <base-branch>   (A8 stays only in the reflog)
then run pair start again.
```

Both are the developer's decision, so `pair start` suggests them and does neither: only a person can
say whether A8 is worth keeping. Discarding is not final straight away: A8 can be recovered from
`git -C app reflog` until it expires.

#### Name taken on one side only

When `<feature-branch>` exists in only one of the two repositories, the name check does not create the
missing half on its own: the same state has different causes, and each needs a different fix.
`pair start` reads **AT**, the commit of app that parent-repo's `<feature-branch>` records, or the tip of app's
`<feature-branch>`, and tells the causes apart from where that commit is.

**In parent-repo, not in app.** `pair start` pushes app before parent-repo, so a failed creation never leaves this half
behind.

| Cause | How to tell | `pair start` |
|---|---|---|
| Branch made by hand in parent-repo (`git switch -c`), or a branch that only changes specifications | AT is on app's `<base-branch>` | Offers to create app's `<feature-branch>` at AT: the only real missing half |
| Half-closed pair: app's pull request was merged and the hosting service deleted app's branch before parent-repo was merged | AT is on app's `<base-branch>`, reached through a merge commit; or parent-repo's `<feature-branch>` already records that merge commit | Creates nothing; suggests `pair finish`, which completes the closing ([D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo)) |
| app's branch deleted or rewritten before it was merged | AT is on no branch of app's remote | Refuses, as in [E10](#e10-recorded-commit-not-on-apps-remote) |
| `pair start` failed while pushing app | Both branches exist locally, neither on the remotes | Retries the push |

**In app, not in parent-repo.** This is the more common case, because customers work directly on app.

| Cause | How to tell | `pair start` |
|---|---|---|
| A customer's branch | No commit of parent-repo records a commit of app's `<feature-branch>` | Asks for another name. Never adopts it: the customer can rewrite or delete it, and parent-repo's pointers would break ([D7](#d7-rewriting-history-coordinated-across-parent-repo-and-app)) |
| `pair start` pushed app, then the push of parent-repo failed | parent-repo's `<feature-branch>` exists locally and records the tip of app's `<feature-branch>` | Retries the push of parent-repo |
| A colleague's `pair start` is halfway | No local `<feature-branch>` in parent-repo; app's `<feature-branch>` has no commits of its own | Stops and names who pushed it (`git -C app log -1 origin/<feature-branch>`); does not take it over |
| Branch made by hand in `app/` and pushed | As above, but app's `<feature-branch>` may have commits of its own | Suggests `pair adopt <feature-branch>` |
| Leftover of a finished pair: parent-repo's branch was deleted after the merge, app's was not | parent-repo's `<base-branch>` records a commit that contains the tip of app's `<feature-branch>` | Suggests deleting the stale branch in app, or another name |

**Decide before creating.** Anything that changes where a branch starts is decided **before** the
branch is created: `pair start` stops, explains, and either waits for the fix or for an explicit flag.
A note printed after creation is acceptable only when the fix is a commit on the new pair, as in
[E2](#e2-apps-remote-is-ahead); otherwise the fix would mean deleting and recreating the pair on both
remotes.

**Adopting a branch of app: `pair adopt <feature-branch>`.** app is the source of truth for the code, so
a branch that exists only in app is code that parent-repo cannot describe yet. `pair adopt` catches up with it:

1. It creates parent-repo's `<feature-branch>` on the **newest commit of parent-repo's `<base-branch>` that records an
   ancestor of the tip of app's `<feature-branch>`**. Starting from the tip of parent-repo's `<base-branch>` would
   inherit a pointer that app's `<feature-branch>` does not contain, so the pair would start broken and the
   specifications would describe code the branch does not have.
2. It records the tip of app's `<feature-branch>` as the first commit of parent-repo's `<feature-branch>`
   ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)), and pushes parent-repo.

If no commit of parent-repo's `<base-branch>` qualifies (app's branch left `<base-branch>` before anything parent-repo
recorded, or forked from another branch), `pair adopt` refuses. It is a separate command because
`pair start` means "new work": a name that already exists in app is either the work you meant to join or
a clash, and only the developer can say which.

#### `pair doctor`: diagnosing recorded commits missing from app

A recorded commit that is missing from the branch of app it belongs to is a property of a pointer,
not of `pair start`. The commit is either on no branch or tag of app's remote
([E10](#e10-recorded-commit-not-on-apps-remote)), or only on another branch
([E11](#e11-recorded-commit-on-another-branch-of-app)). It shows up wherever pointers are read:

| Where | When |
|---|---|
| `pair start` | parent-repo's `<base-branch>` records a commit that app's `origin/<base-branch>` lacks ([E10](#e10-recorded-commit-not-on-apps-remote), [E11](#e11-recorded-commit-on-another-branch-of-app)) |
| `pair finish` | The broken state: AT is on no branch of app's remote ([`pair finish` is resumable](#pair-finish-is-resumable)) |
| `pair rewrite` | Step 4 finds a pointer that the rewritten branch of app does not contain ([D7](#d7-rewriting-history-coordinated-across-parent-repo-and-app)) |
| Any time | A squash merge or a force-push in app leaves older pointers of a branch of parent-repo dangling |

Those commands stay gates. A gate sends you to `pair doctor` only when the diagnosis needs more than
the fetch it has already done: then it refuses with a short message that ends in
`Run: pair doctor <branch>`. A commit on another branch (E11) is diagnosed by the gate itself, with
local commands; a commit on no branch (E10) needs the network and a search of history, so it goes to
`pair doctor`. `pair doctor [<branch>]` does the investigation, on any branch of parent-repo, base or
feature, and also covers E11 when it is run directly, for example on older pointers of a feature branch.

- **Scope.** Every commit of app recorded on the branch, not only the tip: old commits and tags of
  parent-repo need them too.
- **Read-only.** It fetches and searches, but never records, pushes or deletes. Recording a
  replacement or going back to an older pointer is a decision, not a repair, so it prints the
  commands and the developer runs them.
- **Separate from `pair status`.** `pair status` is fast and offline, so it can run often. `pair doctor`
  talks to app's remote and searches history, so it runs only when a gate sends you there.

**Investigation**, for each recorded commit missing from its branch of app (A2 below), from cheapest to most expensive:

| Step | Command | What it tells you |
|---|---|---|
| Who recorded A2, and when | `git log -1 --format='%h %an %ad %s' <branch> -- app` | The person to ask, and the date to compare with merges or force-pushes in app |
| What was recorded before A2 | `git log -p -2 <branch> -- app` | The previous pointer, usually still reachable: a fallback |
| Which branches of app's remote contain A2? | `git -C app branch -r --contains A2` | Another branch: the E11 case, so the question becomes whether that branch is finished. None: go on |
| Is A2 in the local clone? | `git -C app cat-file -e A2^{commit}`, then `git -C app branch -a --contains A2` | If yes, the developer can push it |
| Does app's remote still serve it? | `git -C app fetch origin A2` | Some hosting services serve an unreachable commit by its SHA until garbage collection; worth one try, not something to rely on |
| Was A2 in a pull request? | `git ls-remote origin 'refs/pull/*/head'` (GitHub) or `'refs/merge-requests/*/head'` (GitLab), searched for A2 | The hosting service keeps a pull request's head after its branch is deleted. A match names the pull request, and so the cause: squash or rebase merge, or closed without merging |
| What replaced it? | `git -C app log origin/<base-branch> --grep '(#123)'` for a squash merge of pull request 123; `git range-diff` or `git cherry` after a rebase | A candidate replacement, S |
| Is S equivalent? | `git -C app diff A2 S` | Empty: same content. Otherwise, what S adds or lacks |

**Repair**, printed as commands for the cause found:

| Cause found | Repair |
|---|---|
| On another branch of app, finished | Merge that branch into the expected branch of app, record the merge commit, push ([D6](#d6-closing-a-branch-merge-app-record-merge-parent-repo) order) |
| On another branch of app, still in progress | Record the previous pointer again in the branch of parent-repo; record A2 only once its branch is merged |
| Never pushed, and someone has A2 | Push A2: to `<base-branch>` if it continues `origin/<base-branch>`, otherwise on a branch that is then merged into `<base-branch>` (the state becomes [E11](#e11-recorded-commit-on-another-branch-of-app)) |
| Squash or rebase merge, or force-push | Record S in the branch of parent-repo and push, after `git diff A2 S` shows nothing unexpected |
| Branch deleted without merging | Recover A2 from `refs/pull/…` or from a clone that has it, onto a branch of app; then merge it (as in E11), or record the previous pointer again if parent-repo does not need A2's changes |
| No trace | Record the last pointer of the branch that is still on app's remote, found by walking back `git log -p <branch> -- app`. A2's changes are lost to parent-repo, so check that it still builds |

Recording S repairs the branch from now on. Older commits and tags of parent-repo still point at A2: if
someone has A2, pushing it under `refs/keep/…` in app keeps them working; otherwise they stay broken,
and `pair doctor` is what explains why.

### Level 2. Keep: re-attach after every operation

The hooks of [D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse) do this. After a
checkout, merge or rebase in parent-repo, `sync-app` runs the same checks as `pair start`, on parent-repo's current branch
instead of `<base-branch>`, and with the same split:

- **repairable** states are repaired, always with ordinary checkouts that keep local edits: the branch
  of `app/` is fast-forwarded to the recorded commit after a fetch (as in
  [E5](#e5-apps-base-branch-behind-the-recorded-commit)), and a detached `app/` is switched to it (as in
  [E6](#e6-app-detached-at-the-recorded-commit)). This is the common case after pulling a colleague's
  pair;
- a branch **ahead** of the recorded commit is paired but not aligned: the normal state while
  working. It keeps its commits, with a reminder to record them
  ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)); `pair start` refuses it on
  `<base-branch>` ([E7](#e7-commits-in-app-not-recorded-in-parent-repo)), the hooks never do;
- **refused** states are left as they are, with the message `pair start` would print; when no branch of `app/` has parent-repo's
  name, `app/` stays detached at the recorded commit.

### Level 3. Refuse: commits that break the rule are blocked

- **Inside `app/`:** a `pre-commit` hook refuses any commit while `app/` is on a detached HEAD. This
  is the root cause of commits that no branch publishes. The hook lives in parent-repo; the setup script points
  `core.hooksPath` of `app/`'s **local** configuration (`.git/modules/app/config`) at it. Nothing is
  installed in app or on app's remote, so app still knows nothing about parent-repo.
- **In parent-repo:** the `pre-commit` hook refuses to record a new commit of `app/` when `app/` is detached or
  on a branch whose name differs from parent-repo's.

### Level 4. Override, for the exceptions

`PAIR_ALLOW_DETACHED=1` lets a single command pass the refusals
of level 3, for `git bisect`, inspection of old commits, and emergencies. It is the only bypass the
practice documents.

`pair status` runs the same consistency check and prints, for the current pair, whether it is aligned,
paired (with the commits of app not recorded yet) or broken (with the failed check), the three
versions of `app/`, whether each side is pushed, and which level would act.

**Consequences.**

- The developer works as if on one branch: switching in parent-repo brings `app/` along, pulls fast-forward
  both sides, and a commit cannot land on a detached HEAD by accident.
- One consistency check feeds three users: `pair start` refuses, `pair status` reports which
  check fails, the hooks repair. It is the core of the scripts and must be tested on every
  example, E1 to E14.
- Pushing both branches at creation reserves the name: nobody can create another branch with it.
  Someone with write access to app could still push to our branch; that is handled by access rules on
  app's hosting service, such as branch protection, not by naming.
- Branches of parent-repo with no twin in app (for example a branch that only changes specifications) cannot
  satisfy the rule: they keep recording app's `<base-branch>` and need the override to commit a new pointer,
  or a pair created for them.
- parent-repo and app must use the same name for their default branch (for example both `main`); otherwise the
  rule and `on-demand` break from the first commit.
- A recorded commit that no branch of app contains (after a squash merge, or in an old commit of parent-repo)
  cannot satisfy the rule: `app/` stays detached there, and only the override allows a commit.
- Tools that run plain `git` (CI, IDEs, AI agents) meet the hooks like anyone else, unless they pass
  `--no-verify`; then the refusal of the push in [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand)
  is the last safety net.
- Customers working directly on app are unaffected: their branches simply have no twin in parent-repo.

## D4. Worktrees: initialized by a hook, sharing app's objects

**Context.** A linked worktree of parent-repo gets its own checkout of `app/`, and nothing initializes it:
`app/` is empty and `git submodule status` shows a leading `-`. Each worktree needs
`git submodule update --init`, which clones app again for that worktree, from app's remote and with app's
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
| `post-checkout` with a plain `git submodule update --init` | Downloads and stores app's whole history again for every worktree |
| `--reference … --dissociate` | Copies the objects, so it saves the download but not the disk space |
| **`post-checkout` with `git submodule update --init --reference <main>/.git/modules/app`** | **Chosen** |

**Decision.** We create worktrees with `git worktree add`. The `post-checkout` hook, when the previous
commit is all zeros, runs:

```bash
git submodule update --init --reference "$(git rev-parse --git-common-dir)/modules/app"
```

then attaches `app/` to the branch with parent-repo's name, as in [E6](#e6-app-detached-at-the-recorded-commit) of
[D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches): the initialization
leaves `app/` detached at the recorded commit.

**Consequences.**

- `app/` is ready in every new worktree, and app's history is borrowed from the main checkout through
  `objects/info/alternates`; only missing commits are fetched.
- The reference must be app's clone inside parent-repo (`.git/modules/app`), not parent-repo itself, or nothing is reused.
- Every worktree **depends** on the main checkout's `.git/modules/app`. Never prune or delete it while
  worktrees exist; `git gc` there is safe only if it does not drop objects the worktrees use.
- The files of `app/` are still a full copy per worktree; only the history is shared.
- The saving is in downloads and disk: without `--reference`, every worktree downloads and stores
  app's whole history from app's remote. It could not be measured in the sandbox, whose local remotes let
  Git hard-link objects in both variants; it is to be measured against the real remotes.

## D5. Recording app in parent-repo: one commit per change, with app's message

**Context.** Each commit of parent-repo can record a new commit of app. A recorded pointer says *which* commit
of app, not *what changed*; a reader of parent-repo's history sees `app → 9f8e7d6` and nothing else.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Record only at release of app | parent-repo's branches would not reflect the work in progress; specifications and code drift apart for weeks |
| Record once, when the branch is ready to merge | Between records, parent-repo's branch does not show which code its specifications describe, and a colleague who checks out parent-repo's branch gets old code |
| **Record with each change, with a generated message** | **Chosen** |

**Decision.**

- Every commit in `app/` that belongs to the work is recorded in parent-repo, on the branch with the same name,
  usually together with the matching change to the specifications.
- A `prepare-commit-msg` hook in parent-repo, when `app/` is staged with a new commit and the commit is not a
  merge or an amend, pre-fills the message:
    - the subject is the subject of app's newest commit;
    - a blank line follows for parent-repo's own lines;
    - a footer lists the range and app's commits.

```text
specs: add login rate limit

parent-repo: update spec 4.2 and acceptance tests

app: 1a2b3c4..9f8e7d6
  9f8e7d6 add login rate limit
  5c6d7e8 tests for rate limit
```

**Consequences.**

- `git log` in parent-repo tells the whole story without opening app.
- parent-repo has many more commits that touch `app/`. That is intended: each one is a reviewable pair.
- The footer repeats SHAs of app in parent-repo. app's SHAs are public, so nothing private leaks the other way.

## D6. Closing a branch: merge app, record, merge parent-repo

**Context.** When two branches of parent-repo move `app/` to different commits, merging them produces a
**conflict on the pointer** (`UU app`), not a merge of app's content. parent-repo stores one SHA
per commit; the only way to combine two commits of app is a third commit of app that contains both.

Git merges the pointer by itself only when one side **contains** the other: then it fast-forwards the
submodule. So a merge of parent-repo is clean when the commit recorded on the branch being merged already
contains the commit recorded on the target branch.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Merge parent-repo first, resolve the pointer conflict in the middle of parent-repo's merge | The real merge of code happens inside a conflicted merge of parent-repo, under pressure, and is reviewed nowhere |
| Pick one side's pointer, redo the other later | Loses work silently |
| Only `main` may move the pointer | Contradicts [D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message): feature branches record app with every change |
| **Merge in app first, record app's merge commit in parent-repo, then merge parent-repo** | **Chosen** |

**Decision.** A branch is closed into its starting branch in three steps, by `pair finish`. First,
`pair finish` fetches and checks that `<feature-branch>` is **aligned**
([D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches)): the tip of
`<feature-branch>` in app, locally and on app's remote, is the commit that `<feature-branch>` in parent-repo records, and parent-repo's `<feature-branch>`
is pushed. Otherwise it stops: commits of app not recorded in parent-repo would reach app's starting branch without
any specification change in parent-repo, and commits of parent-repo not pushed would be left out of parent-repo's merge.

1. **Merge in app.** Merge `<feature-branch>` into the starting branch of app, with a **merge commit**,
   and push app. Through a pull request in app when app's `<base-branch>` is protected.
2. **Record in parent-repo.** On `<feature-branch>` in parent-repo, record app's merge commit in `app/` and commit
   ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)).
3. **Merge parent-repo.** Merge `<feature-branch>` into the starting branch of parent-repo. The pointer fast-forwards, because app's
   merge commit contains what the starting branch records.

No squash merges and no rebase merges in app for paired branches: they create commits that do not
contain the branch's commits, so every commit of parent-repo's branch would point at commits that no branch of
app contains once the branch is deleted ([D7](#d7-rewriting-history-coordinated-across-parent-repo-and-app)).

The resulting history, app's merge highlighted in both repositories:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  branch feature-x
  commit id: "A2 code change"
  checkout "app/main"
  merge feature-x id: "AM merge feature-x" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 · app → A1"
  branch feature-x
  commit id: "P2 specs + code · app → A2"
  commit id: "P3 record merge · app → AM"
  checkout "parent-repo/main"
  merge feature-x id: "PM merge feature-x · app → AM" type: HIGHLIGHT
```

The example below shows the case this order avoids, where the merge of app was made while parent-repo's merge was in
conflict. A2 and A3 were made on two branches, `pa` and `pb`, and parent-repo recorded each of them on its own
branch; AM, the merge of app, was made only to resolve parent-repo's conflict:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1 fix 4"
  branch pb
  checkout "app/main"
  commit id: "A2 change on pa"
  checkout pb
  commit id: "A3 change on pb"
  checkout "app/main"
  merge pb id: "AM merge pa and pb" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 · app → A1"
  branch pb
  checkout "parent-repo/main"
  commit id: "P2 bump on pa · app → A2"
  checkout pb
  commit id: "P3 bump on pb · app → A3"
  checkout "parent-repo/main"
  merge pb id: "PM merge pb · app → AM" type: HIGHLIGHT
```

### `pair finish` is resumable

Whether `pair finish` runs in one go depends on how `<base-branch>` is protected on the two hosting
services:

- **Not protected:** the three steps are a short local sequence (merge in app, push, record in parent-repo, merge
  parent-repo, push), and nothing waits.
- **Protected (merges only through pull requests):** `pair finish` cannot run in one go, because it
  waits for someone to approve and merge the pull request. Each run detects which step the pair is at
  and does the next one: the first run checks alignment and opens the pull request in app; once app is
  merged, the next run records the merge commit and merges parent-repo, or opens parent-repo's pull request; the last run
  deletes the branches.

The state lives in the repositories, so no state file is needed. It is read from **AT**, the commit of
app that parent-repo's `<feature-branch>` records, and from app's `origin/<base-branch>`, **not** from app's
`<feature-branch>`, which the hosting service may have deleted after the merge. At the start AT is
also the tip of app's `<feature-branch>`, because the branch is aligned.

| State | How to tell | Next step |
|---|---|---|
| app not merged yet | AT is not on app's `origin/<base-branch>`; app's `<feature-branch>` exists | Open app's pull request, or wait for it |
| app merged, not recorded | AT is on app's `origin/<base-branch>`; parent-repo's `<feature-branch>` still records AT | Record app's merge commit in parent-repo's `<feature-branch>` |
| Recorded, parent-repo not merged | parent-repo's `<feature-branch>` records a commit on app's `<base-branch>` that contains AT | Merge parent-repo, or open parent-repo's pull request |
| Done | parent-repo's `<base-branch>` contains parent-repo's `<feature-branch>` | Delete the branches in parent-repo and app |
| Broken | AT is not on app's `origin/<base-branch>`, and app's `<feature-branch>` is gone | Refuse: app's branch was deleted without a merge, or squash-merged; suggests [`pair doctor`](#pair-doctor-diagnosing-recorded-commits-missing-from-app) |

The second and third rows, in pseudo code:

```text
feature-branch = "login-limit"   # the paired branch, same name in parent-repo and app
base-branch    = "main"          # the branch it started from and merges into

feature-tip-in-app = parent-repo/feature-branch:app                         # AT

if parent-repo/feature-branch != parent-repo/origin/feature-branch:               stop   # parent-repo's feature-branch not pushed
if not is_ancestor(feature-tip-in-app, app/origin/base-branch):   stop   # app's merge not done yet

app-merge-commit = first commit on app/origin/base-branch (first-parent)
                 that contains feature-tip-in-app

record app-merge-commit on parent-repo/feature-branch, commit, push         # step 2
merge parent-repo/feature-branch into parent-repo/base-branch                       # step 3: pointer fast-forwards
delete feature-branch in parent-repo and app
```

The two checks and the search for app's merge commit are plain Git commands:

```bash
git -C app merge-base --is-ancestor "$AT" origin/main          # exit 0: app's merge is done
git -C app rev-list --first-parent --ancestry-path "$AT"..origin/main | tail -1   # app's merge commit
```

During `pair finish` the pair is no longer **paired** in the sense of
[D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches): its reference is app's
`<base-branch>`, not app's `<feature-branch>`. If app's branch is gone, the hooks leave `app/` detached and
the `pre-commit` guard of parent-repo refuses to record the merge commit. So `pair finish` does step 2 itself:
it checks out the merge commit in `app/` and commits with `PAIR_ALLOW_DETACHED=1`. Disabling the
automatic deletion of merged branches in app ([Implementation plan](#implementation-plan), item 9) avoids
the detached state, but the detection above does not depend on it.

### Merging into a running pair: the same order

Bringing `<base-branch>` into a running pair, for example after another pair was closed, is the same
operation as closing in the opposite direction, and it needs the same order. A plain `git merge main`
or `git pull origin main` in parent-repo's `<feature-branch>` merges parent-repo first: parent-repo's branch then records app's newer
merge commit, which app's `<feature-branch>` does not contain, so the pair breaks or the merge conflicts
on the pointer.

1. **Check.** Fetch in parent-repo and in `app/`; both sides clean and paired; parent-repo's `<base-branch>` records a
   commit that app's `origin/<base-branch>` contains.
2. **Merge in app.** In `app/`, on `<feature-branch>`, merge `origin/<base-branch>`. Conflicts in the
   code are resolved here, in app.
3. **Record in parent-repo.** On `<feature-branch>` in parent-repo, record that merge commit
   ([D5](#d5-recording-app-in-parent-repo-one-commit-per-change-with-apps-message)).
4. **Merge in parent-repo.** Merge `origin/<base-branch>`. The commit just recorded contains what parent-repo's
   `<base-branch>` records, so the pointer fast-forwards; only conflicts in the specifications remain.
5. **Push.** `on-demand` pushes app's `<feature-branch>` first.

Only merges: bringing `<base-branch>` in with a rebase rewrites history, so it goes through
`pair rewrite` ([D7](#d7-rewriting-history-coordinated-across-parent-repo-and-app)).

The rule is enforced by a `pre-merge-commit` hook in parent-repo: it refuses a merge whose result records a
commit of app that the branch of `app/` with parent-repo's name does not contain. Git does not run that hook when
the merge stops on a conflict; the `pre-commit` guard of
[D3](#level-3-refuse-commits-that-break-the-rule-are-blocked) catches the commit that concludes it.
Whether the steps also get a command (`pair merge <source>`, of which `pair finish` would be the
reviewed direction) is left open until the manual steps have been used a few times.

**Consequences.**

- The code merge is reviewed in app, where the code is; parent-repo's merge only records it.
- If another pair is closed between step 1 and step 3, step 3 still does not conflict on the pointer:
  both merge commits are on app's `<base-branch>`, so the newer one contains the older one, and Git keeps
  the newer pointer.
- With protected branches, two pull requests per piece of work, merged in a fixed order, and a
  `pair finish` that is run once per step.
- Every merge between paired branches, in either direction, follows the same order: app first, then the
  record, then parent-repo.

## D7. Rewriting history: coordinated across parent-repo and app

**Context.** Every commit of parent-repo points at a commit of app. If a branch of app is rewritten (rebase,
squash, force-push), the commits that parent-repo's history points at are no longer on any branch of app. On a
hosting service they eventually become unreachable, and **those commits of parent-repo fail to check out**.

An illustration (not taken from the sandbox): after the rebase, `P1` points at `A2`, which is left
on the `lost` line, a commit that no branch of app contains any more.

```mermaid
---
config:
  gitGraph:
    mainBranchName: "app/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "A1"
  branch lost
  commit id: "A2 original" type: REVERSE
  checkout "app/main"
  commit id: "A2' rebased"
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "parent-repo/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "P1 bump · app → A2"
  commit id: "P2 bump · app → A2'"
```

How long a remote keeps serving such a commit by its SHA depends on the hosting service and its
garbage collection; it is not something to rely on. This was **not reproduced**: the sandbox's local
remote still served the old commit after the force-push.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Never rewrite shared branches of app | Too strict for our workflow: we rebase and clean up paired branches |
| Rewrite only feature branches | Still leaves the same problem on the feature branch of parent-repo, whose commits record app |
| Allow rewrites, keep every old commit alive with tags in app | Tags are fetched by every clone of app and pile up with each rewrite; the pointers in parent-repo's branch still name the old commits |
| **Rewrite app and parent-repo together, with a script that remaps every pointer** | **Chosen** |

**Decision.** History may be rewritten on any branch, but only as a pair, by `pair rewrite`:

1. **Announce** when needed. If more than one person has commits on the branch, in parent-repo or in app, since it
   left its starting branch, the script stops until the rewrite has been announced to the team
   (`--announced`). Everyone else must stop pushing to the pair until step 6.
2. **Rewrite app.** The script runs the rebase inside `app/` itself and collects the map from old to new
   commits from the rebase's `post-rewrite` input. It sets `core.hooksPath` only for that command, so
   nothing is installed in app.
3. **Rewrite parent-repo.** The script rewrites parent-repo's branch with the same name, replacing every recorded commit
   of app with its new twin from the map. A commit of app that was squashed maps to the commit that
   contains it.
4. **Verify.** Every pointer in the rewritten branch of parent-repo must be contained in the rewritten branch of
   app. The script stops before pushing if one is not, and suggests
   [`pair doctor`](#pair-doctor-diagnosing-recorded-commits-missing-from-app) for that pointer.
5. **Push** with `--force-with-lease`, app first, then parent-repo.
6. **Others reset** their local pair with `pair sync --reset <feature-branch>`.

For branches that parent-repo's tags or releases point into, such as `main`, the script also keeps the old
commits of app reachable under `refs/keep/<branch>/<date>` in app before it pushes, so old tags of parent-repo keep
working. Refs outside `refs/heads/` and `refs/tags/` are not fetched by a normal clone of app, but they
are visible to `git ls-remote`.

**Consequences.**

- Rebases and clean-ups stay possible without dangling pointers in parent-repo's branch.
- A rewrite of a shared branch is an event: announced, done by one person, followed by a reset for
  everyone.
- The map relies on the script running the rebase in app. A rewrite made by hand, or in app by a customer,
  cannot be remapped automatically; the verification in step 4 is then the only safety.

## D8. Distributing the setup: versioned hooks and a setup script

**Context.** None of the settings above travels with the repository. `.git/config` and `.git/hooks/`
are not versioned, so every clone of parent-repo starts with the unsafe defaults.

**Options evaluated:**

| Option | Why discarded |
|---|---|
| Document the settings and let everyone apply them | Every new clone starts unsafe until someone remembers |
| Hooks copied into `.git/hooks/` by a script | The copy goes stale when the hooks change |
| **Hooks versioned in parent-repo, `core.hooksPath` set by a setup script** | **Chosen** |

**Decision.** The hooks live in parent-repo under `.githooks/`. A setup script, run once per clone, sets:

| Setting | Value | Why |
|---|---|---|
| `core.hooksPath` | `.githooks` | Enables the versioned hooks; relative, so it works in every worktree |
| `core.hooksPath` in `app/`'s local configuration | `../.githooks/app` | [D3](#d3-paired-branches-enforced-our-own-layer-not-submodulepropagatebranches): blocks commits on a detached `app/`; relative to `app/`, so `sync-app` sets it again in each new worktree |
| `push.recurseSubmodules` | `on-demand` | [D1](#d1-publishing-order-app-before-parent-repo-with-on-demand) |
| `submodule.recurse` | `false` | [D2](#d2-keeping-app-on-the-pointer-hooks-not-submodulerecurse); overrides a global `true` |
| `diff.submodule` | `log` | Diffs of parent-repo list app's commits instead of two SHAs |
| `status.submoduleSummary` | `true` | `git status` shows how far `app/` is from the pointer |

It then initializes `app/` and checks out the branch with parent-repo's name in it, if one exists.

**Consequences.**

- A change to a hook reaches everyone with the next pull of parent-repo.
- The setup still has to be run once per clone. The hooks check that it was (for example, that
  `push.recurseSubmodules` is set) and print a warning if not.

## Implementation plan

Everything lives in parent-repo. Proposed layout: hooks in `.githooks/`, shared logic and commands in
`scripts/submodule/`.

| # | Item | Implements | Behaviour |
|---|---|---|---|
| 0 | `scripts/submodule/pair-check` | D3 | First checks the layout: `.gitmodules` must declare exactly one submodule, at the path `app`; otherwise it prints a warning (see below) and the rest of its result may be wrong. Then the consistency check: fetches, reads AX, evaluates the five checks in order, and returns consistent, repairable (with the repair) or refused (with the failed check and the message); never changes anything itself |
| 1 | `scripts/submodule/setup` | D3, D8 | Sets the configuration table of D8, including `core.hooksPath` in `app/`'s local configuration; initializes `app/`; runs the layout check of item 0 and prints its warning; idempotent |
| 2 | `scripts/submodule/sync-app` | D2, D3, D4 | Shared by the hooks. New worktree: `update --init --reference`. Otherwise: calls `pair-check` on parent-repo's current branch and applies only the repairs it returns (fast-forward to the recorded commit, switch); else `git submodule update`. Reports ahead, behind and conflicts; never forces |
| 3 | `.githooks/post-checkout` | D2, D4 | Calls `sync-app` when flag is `1`; passes "new worktree" when the previous commit is all zeros |
| 4 | `.githooks/post-merge` | D2 | Calls `sync-app` |
| 5 | `.githooks/post-rewrite` | D2 | Calls `sync-app` when the argument is `rebase` |
| 6 | `.githooks/pre-commit` | D2, D3 | Refuses a staged `app/` that is an ancestor of `HEAD`'s (bypass `ALLOW_APP_REWIND=1`), and a new `app/` commit while `app/` is detached or on a branch with another name (bypass `PAIR_ALLOW_DETACHED=1`); warns if the setup was not run |
| 6b | `.githooks/app/pre-commit` | D3 | Installed in `app/`'s local configuration; refuses commits on a detached HEAD in `app/`; bypass `PAIR_ALLOW_DETACHED=1` |
| 6c | `.githooks/pre-merge-commit` | D6 | Refuses a merge in parent-repo whose result records a commit of app that the branch of `app/` with parent-repo's name does not contain: merges between paired branches go app first; bypass `PAIR_ALLOW_DETACHED=1` |
| 7 | `.githooks/prepare-commit-msg` | D5 | Pre-fills subject and `app: <old>..<new>` footer when `app/` is staged; skips merges, amends and messages given with `-m` |
| 8 | `scripts/submodule/pair` | D3, D6, D7 | Uses `pair-check`; subcommands `start` (name check with diagnosis of a name taken on one side, consistency check, suggestion of E2, `--dry-run`), `adopt` (catches up with a branch that exists only in app), `status` (aligned, paired or broken), `doctor` (read-only diagnosis of recorded commits missing from app's remote, with repair commands), `finish` (refuses unless aligned; resumable, reads its state from AT and app's `origin/<base-branch>`), `rewrite`, `sync --reset` |
| 9 | Hosting settings for app | D3, D6 | Merge commits allowed for paired branches; squash and rebase merges disabled or avoided; automatic deletion of merged branches disabled, so a merged pull request does not leave a half-closed pair |

**Layout check.** Items 0 and 1 read the submodule paths from `.gitmodules`:

```bash
git config -f .gitmodules --get-regexp '^submodule\..*\.path$'
# expected: exactly one line, ending in " app"
```

```text
warning: pair expects exactly one submodule, at app/; .gitmodules declares: app, lib.
The pair commands and hooks only handle app/; other submodules are ignored.
```

The check warns and does not refuse: a second submodule that nobody edits is harmless, and refusing
would block every switch and commit in parent-repo through the hooks.

**Order:** 0 → 1 → 2 → 3, 4, 5 → 6, 6b, 6c → 7 → `pair start` and `pair status` → `pair doctor` → `pair adopt` → `pair finish` → `pair rewrite`.
Each item is tested in a sandbox with two local bare repositories first, then against two test repositories on the real
hosting service, before the next one.

**To verify before or during implementation:**

- `on-demand` with a new branch of `app/` that has no upstream: is `push.autoSetupRemote` needed in
  `app/`, or must `pair start` push the branch first?
- Whether `git rebase` also triggers `post-checkout`, so `sync-app` may run twice (it must be
  idempotent anyway).
- Whether merging into a running pair ([D6](#merging-into-a-running-pair-the-same-order)) gets its own
  command (`pair merge <source>` or `pair update`), or stays a documented sequence enforced by the
  `pre-merge-commit` guard.
- Whether `<base-branch>` is protected on parent-repo's and app's hosting services, which decides whether
  `pair finish` runs in one go or once per step.
- How long app's hosting service keeps serving commits that no branch contains (the case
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
