---
title: "Git Multi-Repo Sync with Git Submodules: A Hands-On Tutorial"
description: "A guided, reproducible walk-through, one command at a time with its real output, of the shape where the private repository mounts the public one as a submodule: pointer bumps, pushes, the Git settings that remove the daily friction, worktrees, same-name branches and conflicts."
abstract: "Tutorial: in a reproducible sandbox we build the A-mounts-B shape with Git submodules, see that nothing is copied and B knows nothing about A, and try the settings push.recurseSubmodules, submodule.recurse and submodule.propagateBranches, with their silent failures and one case of lost work."
type: tutorial
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with Git Submodules: A Hands-On Tutorial

## 📘 Purpose & Scope

In this tutorial we build, in a throwaway sandbox, the other shape of the problem: the public
repository **B** is the source of truth for the code, and the private repository **A** holds the
specifications and **mounts B** as a submodule at `app/`. Nothing is copied or projected.

We go one command at a time. Along the way we deliberately run into the failures that submodules
cause with the default settings, then turn on the Git settings that prevent them, and see what each
one changes. By the end we will know how a pointer bump, a push, a pull, a worktree, a shared branch
name and a conflict behave across the two repositories.

Every command is followed by the output it printed. The sandbox fixes the commit dates, so **the
SHAs you get are the ones on this page**: if a SHA differs, a step was skipped or changed. The scenario
numbers in the headings (S1, S3, …) refer to
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md),
where S2 and S5a–d do not apply to this shape.

This page shows *what* happens. *Why* it happens, and the practice we adopt as a result, is in
[Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape](git-multi-repo-sync-submodule-explanation.md); the
💡 boxes after the steps link to the matching section.

> [!IMPORTANT]
> A change that touches both the code and the specifications is **two commits in two repositories**,
> tied together only by the pointer. There is no atomic commit across them.

## What we will build

We play three people, each with a clone, around two hosted repositories:

| Path under `$LAB` | Role |
|---|---|
| `B.git` | Bare repository standing in for the public hosting of B |
| `A.git` | Bare repository standing in for the private hosting of A |
| `customer/` | A clone of B, used by someone who works on B directly |
| `alice/` | A clone of A: the developer who sets things up |
| `bob/` | A second clone of A: a colleague of Alice |

## Prerequisites

- Git 2.56.
- A shell where you can set environment variables. Every step assumes the variables of step 0 are
  still set; if you open a new terminal, run step 0 again (without deleting `$LAB`).

## 0. Prepare the sandbox

We start in an empty directory:

```console
$ export LAB="$HOME/tmp/submodule-lab"
$ mkdir -p "$LAB"
```

First we create a Git configuration that only the sandbox uses. `protocol.file.allow = always` is needed because
the submodule URL is a local path:

```console
$ cat > "$LAB/gitconfig" <<'EOF'
[user]
	name = Lab User
	email = lab@example.test
[init]
	defaultBranch = main
[commit]
	gpgsign = false
[protocol "file"]
	allow = always
EOF
```

Then we point Git to it and fix the dates, so that our SHAs match the ones on this page:

```console
$ export GIT_CONFIG_GLOBAL="$LAB/gitconfig" GIT_CONFIG_SYSTEM=/dev/null
$ export GIT_AUTHOR_DATE="2026-12-01T10:00:00+01:00" GIT_COMMITTER_DATE="2026-12-01T10:00:00+01:00"
```

Don't worry about your own `~/.gitconfig`, signing or hooks: Git ignores them while these variables
are set.

## 1. Create B, the public repository

We create the hosted repository and the customer's working clone of it:

```console
$ git init --bare -q "$LAB/B.git"
$ git clone -q "$LAB/B.git" "$LAB/customer"
warning: You appear to have cloned an empty repository.
$ cd "$LAB/customer"
```

We add the first file and publish it:

```console
$ echo v1 > main.txt
$ git add main.txt
$ git commit -q -m "app: initial"
$ git push -q origin main
```

B now holds one commit. You should see the same SHA:

```console
$ git -C "$LAB/B.git" log --oneline
0967ea1 app: initial
```

## 2. Create A and mount B as `app/` (S1)

Now we create the hosted repository of A and Alice's clone of it:

```console
$ git init --bare -q "$LAB/A.git"
$ git clone -q "$LAB/A.git" "$LAB/alice"
warning: You appear to have cloned an empty repository.
$ cd "$LAB/alice"
```

We add the private material:

```console
$ mkdir specs
$ echo SECRET-SPEC-1 > specs/spec.md
$ git add specs
$ git commit -q -m "specs: add spec"
```

Then we mount B. The URL `../B.git` is relative to A's own remote (`$LAB/A.git`), so it resolves to
`$LAB/B.git`; on a hosting service the same relative URL keeps working for every clone of A:

```console
$ git submodule add ../B.git app
Cloning into '$LAB/alice/app'...
done.
```

Let's look at what was staged. `.gitmodules` maps the path to the URL, and `app` is a single entry, not a
directory of files:

```console
$ cat .gitmodules
[submodule "app"]
	path = app
	url = ../B.git
$ git status --short
A  .gitmodules
A  app
$ git diff --cached --submodule
diff --git a/.gitmodules b/.gitmodules
new file mode 100644
index 0000000..4a73bb6
--- /dev/null
+++ b/.gitmodules
@@ -0,0 +1,3 @@
+[submodule "app"]
+	path = app
+	url = ../B.git
Submodule app 0000000...0967ea1 (new submodule)
```

We commit and look at the tree. Mode `160000` with type `commit` is the pointer: A stores B's commit SHA
and nothing else of B:

```console
$ git commit -q -m "mount B as app/"
$ git ls-tree HEAD
100644 blob 4a73bb66c951badd90bff7e0814d1b58a456dcb9	.gitmodules
160000 commit 0967ea1663e2e45b92dccb9a961ab167b522dadb	app
040000 tree 6628bbe5a0c5209f123bed20708ab9df8a10e7a9	specs
$ git push -q origin main
```

> 💡 **Why:** [A pointer, not content](git-multi-repo-sync-submodule-explanation.md#a-pointer-not-content)

## 3. Check that B knows nothing about A (S3)

We audit a **fresh clone** of B, never a working directory:

```console
$ git clone -q "$LAB/B.git" "$LAB/audit-B"
$ git -C "$LAB/audit-B" log --all --format="%h %ae %s"
0967ea1 lab@example.test app: initial
$ git -C "$LAB/audit-B" log --all -p | grep -c -i -E "specs|SECRET|A\.git"
0
```

`grep -c` prints `0` and exits 1 when nothing matches. B contains no path, text or URL of A, by
construction. (The reverse shape, a public repository pointing at a private submodule, would expose
the URL and the SHAs.)

## 4. Clone A as a second developer

Bob joins. `--recurse-submodules` clones A and then B into `app/`:

```console
$ git clone -q --recurse-submodules "$LAB/A.git" "$LAB/bob"
$ cd "$LAB/bob"
$ git submodule status
 0967ea1663e2e45b92dccb9a961ab167b522dadb app (heads/main)
$ git -C app status
HEAD detached at 0967ea1
nothing to commit, working tree clean
```

`app/` is on a **detached HEAD** at the recorded commit, not on a branch. This matters in step 7.4.

The two histories now look like this:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "0967ea1 app: initial"
  commit id: "ba505d4 customer: add feature"
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "c07aefe specs: add spec"
  commit id: "a880161 mount B as app/ · app → 0967ea1"
  commit id: "47750a0 bump app · app → ba505d4"
```

> 💡 **Why:** [Why `app/` is on a detached HEAD](git-multi-repo-sync-submodule-explanation.md#why-app-is-on-a-detached-head)

## 5. Bring a customer's change into A (S4, S7, S11)

The customer commits to B directly, with their own identity:

```console
$ cd "$LAB/customer"
$ echo feature > feature.txt
$ git add feature.txt
$ git commit -q -m "customer: add feature" --author="Customer Dev <dev@client.test>"
$ git push -q origin main
```

Alice moves the pointer to B's latest `main`. `--remote` means "the tip of the remote branch", not
"the commit recorded in A":

```console
$ cd "$LAB/alice"
$ git submodule update --remote app
From $LAB/B
   0967ea1..ba505d4  main       -> origin/main
Submodule path 'app': checked out 'ba505d4f9431a1d615ed790772da7e19d89eeaf2'
```

Before committing, we inspect the change. `--submodule` lists the commits between the two pointers:

```console
$ git status --short
 M app
$ git diff --submodule
Submodule app 0967ea1..ba505d4:
  > customer: add feature
```

We record and publish the new pointer:

```console
$ git add app
$ git commit -q -m "bump app: customer feature"
$ git push -q origin main
```

Let's check both histories. A gained **one** commit, the bump; the customer commit lives only in B, with its
author intact. Nothing comes back to B, so there is no echo:

```console
$ git log --format="%h %an | %s"
47750a0 Lab User | bump app: customer feature
a880161 Lab User | mount B as app/
c07aefe Lab User | specs: add spec
$ git -C app log -1 --format="%h %an | %s"
ba505d4 Customer Dev | customer: add feature
```

> 💡 **Why:** [Two repositories, two histories](git-multi-repo-sync-submodule-explanation.md#two-repositories-two-histories)

## 6. Change `app/` from A with the default settings: the silent failure

`app/` is detached after `submodule update`:

```console
$ git -C app status
HEAD detached at ba505d4
nothing to commit, working tree clean
```

We put it on a branch before committing. The local `main` of the submodule was created at clone time and
is behind, so we fast-forward it:

```console
$ git -C app switch main
Previous HEAD position was ba505d4 customer: add feature
Switched to branch 'main'
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
$ git -C app pull -q --ff-only
```

We commit inside `app/` (this is a commit of B), then record the new pointer in A:

```console
$ echo fix > app/fix.txt
$ git -C app add fix.txt
$ git -C app commit -q -m "app: fix from A"
$ git status --short
 M app
$ git add app
$ git commit -q -m "bump app: fix from A"
```

Now we push A only, as we would in any repository:

```console
$ git push origin main
To $LAB/A.git
   47750a0..9fa2845  main -> main
```

The push succeeded, but B never received the commit:

```console
$ git -C "$LAB/B.git" log --oneline -1
ba505d4 customer: add feature
```

A now points at a commit that exists only on Alice's machine. Every fresh clone of A fails
(exit 128):

```console
$ git clone -q --recurse-submodules "$LAB/A.git" "$LAB/check-1"
fatal: git upload-pack: not our ref 3006e11da39278d67032c27e07f84fffcedcb940
fatal: remote error: upload-pack: not our ref 3006e11da39278d67032c27e07f84fffcedcb940
fatal: Fetched in submodule path 'app', but it did not contain 3006e11da39278d67032c27e07f84fffcedcb940. Direct fetching of that commit failed.
```

This is the silent failure the step is named after. We recover by pushing B from `app/`, then check
with a new clone:

```console
$ git -C app push -q origin main
$ git clone -q --recurse-submodules "$LAB/A.git" "$LAB/check-2"
$ git -C "$LAB/check-2/app" log --oneline -1
3006e11 app: fix from A
```

> 💡 **Why:** [Publishing order: B before A](git-multi-repo-sync-submodule-explanation.md#d2-publishing-order-b-before-a-with-on-demand)

## 7. Push B before A: `push.recurseSubmodules`

We prepare a new change in `app/` and its bump in A, as in step 6:

```console
$ echo fix2 > app/fix2.txt
$ git -C app add fix2.txt
$ git -C app commit -q -m "app: fix 2"
$ git add app
$ git commit -q -m "bump app: fix 2"
```

### 7.1 `check`: refuse to push A

```console
$ git config push.recurseSubmodules check
$ git push origin main
The following submodule paths contain changes that can
not be found on any remote:
  app

Please try

	git push --recurse-submodules=on-demand

or cd to the path and use

	git push

to push them to a remote.

fatal: Aborting.
fatal: the remote end hung up unexpectedly
```

Exit 128; nothing was pushed to A or B.

### 7.2 `on-demand`: push B, then A

```console
$ git config push.recurseSubmodules on-demand
$ git push origin main
Pushing submodule 'app'
To $LAB/B.git
   3006e11..5298b7f  main -> main
To $LAB/A.git
   9fa2845..a11c17b  main -> main
$ git -C "$LAB/B.git" log --oneline -1
5298b7f app: fix 2
```

One command, two pushes, B first. If the push of B fails, A is not pushed.

### 7.3 `app/` on a branch with another name

`on-demand` pushes, inside `app/`, **the branch with the same name as the branch pushed in A**, not the
branch checked out in `app/`. Let's work on a topic branch in `app/` while A stays on `main`:

```console
$ git -C app switch -c topic-z
Switched to a new branch 'topic-z'
$ echo z > app/z.txt
$ git -C app add z.txt
$ git -C app commit -q -m "app: z on topic-z"
$ git add app
$ git commit -q -m "bump app: z"
$ git push origin main
Pushing submodule 'app'
Everything up-to-date
The following submodule paths contain changes that can
not be found on any remote:
  app

Please try

	git push --recurse-submodules=on-demand

or cd to the path and use

	git push

to push them to a remote.

fatal: Aborting.
fatal: the remote end hung up unexpectedly
```

Git pushed `app`'s `main` (already up to date), so the commit on `topic-z` was still missing and the
push of A was refused (exit 128). A plain `git push` without arguments behaves the same way. We bring the
commit onto the branch with the matching name, then push again:

```console
$ git -C app switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
$ git -C app merge --ff-only topic-z
Updating 5298b7f..25a1fe0
Fast-forward
 z.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 z.txt
$ git push origin main
Pushing submodule 'app'
To $LAB/B.git
   5298b7f..25a1fe0  main -> main
To $LAB/A.git
   a11c17b..5043051  main -> main
```

### 7.4 `app/` on a detached HEAD

Bob pulls Alice's work and updates `app/`, which leaves it detached:

```console
$ cd "$LAB/bob"
$ git pull -q
$ git submodule update
Submodule path 'app': checked out '25a1fe08d7647a39a8fab2620336901764953aec'
$ git -C app status
HEAD detached at 25a1fe0
nothing to commit, working tree clean
```

He commits in `app/` without switching to a branch, and bumps A:

```console
$ echo bob > app/bob.txt
$ git -C app add bob.txt
$ git -C app commit -q -m "app: change by bob"
$ git add app
$ git commit -q -m "bump app: change by bob"
$ git -c push.recurseSubmodules=on-demand push origin main
Pushing submodule 'app'
To $LAB/B.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '$LAB/B.git'
hint: Updates were rejected because a pushed branch tip is behind its remote
hint: counterpart. If you want to integrate the remote changes, use 'git pull'
hint: before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
Unable to push submodule 'app'
fatal: failed to push all needed submodules
fatal: the remote end hung up unexpectedly
```

As in 7.3, Git pushed Bob's local `main` of `app/`, which is still at the clone-time commit, and B
rejected it (exit 128). Nothing is lost and A was not pushed. We push the detached commit
explicitly, then push A:

```console
$ git -C app push origin HEAD:main
To $LAB/B.git
   25a1fe0..60462f2  HEAD -> main
$ git -c push.recurseSubmodules=on-demand push origin main
To $LAB/A.git
   5043051..0319f08  main -> main
```

Lesson: to avoid 7.3 and 7.4, always run `git -C app switch <same branch as A>` and
`git -C app pull --ff-only` **before** committing in `app/`.

> 💡 **Why:** [What `on-demand` actually pushes](git-multi-repo-sync-submodule-explanation.md#what-on-demand-actually-pushes)

## 8. The stale pointer trap without `submodule.recurse`

Alice publishes another change (the commands are those of step 6, with `on-demand` now set):

```console
$ cd "$LAB/alice"
$ git pull -q
$ git submodule update
Submodule path 'app': checked out '60462f249eedc08473d7ba4bcfe48a1ed5d1df92'
$ git -C app switch main
Previous HEAD position was 60462f2 app: change by bob
Switched to branch 'main'
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
$ git -C app pull -q --ff-only
$ echo fix3 > app/fix3.txt
$ git -C app add fix3.txt
$ git -C app commit -q -m "app: fix 3"
$ git add app
$ git commit -q -m "bump app: fix 3"
$ git push -q origin main
Pushing submodule 'app'
To $LAB/B.git
   60462f2..0db5994  main -> main
```

Bob pulls. A's pointer moves, but `app/` stays on the old commit:

```console
$ cd "$LAB/bob"
$ git pull -q
$ git status --short
 M app
$ git diff --submodule
Submodule app 0db5994..60462f2 (rewind):
  < app: fix 3
```

`(rewind)` and `<` mean that the checkout of `app/` is **behind** what A records. Bob then makes an
unrelated edit and commits with `-a`:

```console
$ echo note >> specs/spec.md
$ git commit -q -a -m "specs: unrelated edit"
$ git show --stat --format=%s HEAD
specs: unrelated edit

 app           | 2 +-
 specs/spec.md | 1 +
 2 files changed, 2 insertions(+), 1 deletion(-)
$ git diff --submodule HEAD~1 HEAD -- app
Submodule app 0db5994..60462f2 (rewind):
  < app: fix 3
```

The `specs:` commit **also moved the pointer back**, silently undoing Alice's bump. We undo the commit
(it is not pushed yet), update `app/`, and commit again:

```console
$ git reset -q HEAD~1
$ git submodule update
Submodule path 'app': checked out '0db59942f6ba52f0e178d6ae4dca1daa05893853'
$ git status --short
 M specs/spec.md
$ git commit -q -a -m "specs: unrelated edit"
$ git show --stat --format=%s HEAD
specs: unrelated edit

 specs/spec.md | 1 +
 1 file changed, 1 insertion(+)
```

> 💡 **Why:** [Keeping the checkout on the pointer](git-multi-repo-sync-submodule-explanation.md#d3-keeping-app-on-the-pointer-hooks-not-submodulerecurse)

## 9. Keep `app/` on the recorded commit: `submodule.recurse`

`submodule.recurse=true` applies `--recurse-submodules` by default to `checkout`, `switch`, `pull`,
`fetch`, `reset`, `restore`, `grep` and `push` (not to `clone`). On `push` it means `on-demand`, so
step 7's setting is implied. Bob turns it on and publishes his `specs:` commit:

```console
$ git config submodule.recurse true
$ git push origin main
To $LAB/A.git
   ac053e1..27c3888  main -> main
```

### 9.1 `git pull` updates `app/`

Alice publishes another change:

```console
$ cd "$LAB/alice"
$ git pull -q
$ git submodule update
$ git -C app switch main
Already on 'main'
Your branch is up to date with 'origin/main'.
$ git -C app pull -q --ff-only
$ echo fix4 > app/fix4.txt
$ git -C app add fix4.txt
$ git -C app commit -q -m "app: fix 4"
$ git add app
$ git commit -q -m "bump app: fix 4"
$ git push -q origin main
Pushing submodule 'app'
To $LAB/B.git
   0db5994..cd87b1f  main -> main
```

Bob pulls. The pull fetches B too and checks out the new pointer; nothing is left to fix:

```console
$ cd "$LAB/bob"
$ git pull
From $LAB/A
   27c3888..91bb11c  main       -> origin/main
Fetching submodule app
From $LAB/B
   0db5994..cd87b1f  main       -> origin/main
Updating 27c3888..91bb11c
Fast-forward
 app | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
$ git status --short
$ git submodule status
 cd87b1f92b1f729f91cd485eb3212d841c66bb89 app (remotes/origin/HEAD)
```

### 9.2 `git switch` updates `app/`

We switch to a branch of A whose pointer is older, and back:

```console
$ git switch -c old HEAD~3
Switched to a new branch 'old'
$ git submodule status
 60462f249eedc08473d7ba4bcfe48a1ed5d1df92 app (heads/main-5-g60462f2)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
$ git submodule status
 cd87b1f92b1f729f91cd485eb3212d841c66bb89 app (remotes/origin/HEAD)
```

After every pull or switch, `app/` is again on a detached HEAD (step 7.4).

### 9.3 Uncommitted edits in `app/`: lost or refused

> [!CAUTION]
> **An uncommitted edit in `app/` was silently discarded by `git switch`.** The edited file was the
> same in both pointers; the switch exited 0. Commit or stash inside `app/` before switching A.

We edit a file that is identical in both pointers, then switch:

```console
$ echo dirty >> app/main.txt
$ git -C app status --short
 M main.txt
$ git switch old
Switched to branch 'old'
$ git -C app status --short
$ cat app/main.txt
v1
```

The line `dirty` is gone. With `submodule.recurse=false`, or with `git -C app checkout <commit>`, the
same edit was kept (` M main.txt`).

Why: with `submodule.recurse=true`, `git switch` runs two commands inside `app/` (seen with
`GIT_TRACE=1`). First a dry run, `git read-tree -n -m <old> <new>`, which refuses only if a modified
file is one that differs between the two pointers. Then the real update, `git read-tree -u --reset
<new>`, which rewrites every tracked file to the target commit. `main.txt` is the same in both
pointers, so the check passes and `--reset` overwrites it.

Now we edit a file that differs between the pointers (`fix3.txt` does not exist in the older one), then
switch:

```console
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
$ echo dirty >> app/fix3.txt
$ git switch old
error: Entry 'app/fix3.txt' not uptodate. Cannot merge.
error: Submodule 'app' could not be updated.
error: Cannot update submodule:
	app

Aborting
```

Refused (exit 1), the edit is kept. We restore the file:

```console
$ git -C app restore fix3.txt
$ git status --short
```

> 💡 **Why:** [What it costs: lost uncommitted edits](git-multi-repo-sync-submodule-explanation.md#what-it-costs-lost-uncommitted-edits)

## 10. Linked worktrees (S6)

`submodule.recurse` does **not** populate `app/` in a new worktree:

```console
$ git worktree add -q ../bob-wt -b wt
$ git -C ../bob-wt submodule status
-cd87b1f92b1f729f91cd485eb3212d841c66bb89 app
$ ls -A ../bob-wt/app
```

The leading `-` means "not initialized", and `app/` is empty. We can initialize it by hand:

```console
$ git -C ../bob-wt submodule update --init
Cloning into '$LAB/bob-wt/app'...
done.
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
$ git -C ../bob-wt submodule status
 cd87b1f92b1f729f91cd485eb3212d841c66bb89 app (heads/main)
```

Or we let a hook do it. `git worktree add` runs the `post-checkout` hook of the main repository, with `1`
as third argument for a branch checkout. We create the hook:

```console
$ cat > .git/hooks/post-checkout <<'EOF'
#!/bin/sh
# $3 is 1 for a branch checkout, including git worktree add
[ "$3" = 1 ] && [ -f .gitmodules ] && git submodule update --init --recursive
exit 0
EOF
$ chmod +x .git/hooks/post-checkout
```

We add a worktree. The hook clones B into the worktree's `app/`:

```console
$ git worktree add ../bob-wt2 -b wt2
Preparing worktree (new branch 'wt2')
HEAD is now at 91bb11c bump app: fix 4
Cloning into '$LAB/bob-wt2/app'...
done.
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
$ git -C ../bob-wt2 submodule status
 cd87b1f92b1f729f91cd485eb3212d841c66bb89 app (heads/main)
```

Each worktree gets its own clone of B.

### 10.1 Reuse B's objects with `--reference`

`git submodule update --init --reference <repo>` clones B into the worktree but borrows the objects
that `<repo>` already has. Point it at B's clone inside the main repository, not at the main
repository itself:

```console
$ git worktree add -q ../bob-wt3 -b wt3
$ git -C ../bob-wt3 submodule update --init --reference "$LAB/bob/.git/modules/app"
Cloning into '$LAB/bob-wt3/app'...
done.
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
```

Checks run in a sandbox with Git 2.56.0:

- It is still a clone: git contacts B's remote and fetches only the objects missing from the reference.
- With `--reference ../main-repo` the command also succeeds, but the borrowed objects are A's, so
  nothing is reused.
- The worktree's `app/` now depends on the main repository's `.git/modules/app`. If that is pruned or
  deleted, the worktree can break. Add `--dissociate` to copy the objects in and drop the dependency;
  the disk saving is then gone.
- The disk and network saving was not measured: the sandbox used local paths for B, where both
  variants took the same space.

To do it on every `git worktree add`, put `--reference` in the `post-checkout` hook from step 10.
`git rev-parse --git-common-dir` returns the main repository's `.git` from inside any worktree:

```console
$ cat > .git/hooks/post-checkout <<'EOF'
#!/bin/sh
# $3 is 1 for a branch checkout, including git worktree add
[ "$3" = 1 ] && [ -f .gitmodules ] && git submodule update --init --recursive \
  --reference "$(git rev-parse --git-common-dir)/modules/app"
exit 0
EOF
$ git worktree add ../bob-wt4 -b wt4
$ git -C ../bob-wt4 submodule status
 cd87b1f92b1f729f91cd485eb3212d841c66bb89 app (heads/main)
```

The path names `app`, so this fits a repository with one submodule. Hooks live in `.git/hooks` and are
not shared by `git clone`: each developer installs it once.

> 💡 **Why:** [Worktrees](git-multi-repo-sync-submodule-explanation.md#d4-worktrees-initialized-by-a-hook-sharing-bs-objects)

## 11. Branches with the same name: `submodule.propagateBranches` (experimental)

Step 7.3 showed that `on-demand` needs the branch in `app/` to have the same name as the branch in A.
`submodule.propagateBranches` (experimental in Git 2.56) makes `git branch` create it. It works only
together with `submodule.recurse=true` (step 9); with `submodule.recurse` off, `git branch` creates the
branch in A and silently skips `app/`. We set both:

```console
$ git config submodule.recurse true
$ git config submodule.propagateBranches true
$ git branch feature/x
submodule 'app': creating branch 'feature/x'
$ git -C app branch --list
* (HEAD detached from 0db5994)
  feature/x
  main
```

> [!WARNING]
> Only `git branch <name>` propagates: `git switch -c` and `git checkout -b` create the branch in A
> but not in `app/`. To create a branch and move onto it, run `git branch feature/x`, then
> `git switch feature/x`.

In `app/`, `feature/x` starts at the commit that A's current commit records for `app` (the one
`git submodule status` shows), not at `main` of B and not at the current HEAD of `app/`. If `app/` has
moved ahead of the pointer, the new branch is still at the older commit. To start from another commit,
use one of these:

```console
$ git -C app branch -f feature/x main      # after git branch feature/x: move the branch
$ git -C app switch -c feature/x main      # instead of git branch: create it in app/ directly
```

The second form does not need `submodule.propagateBranches`, but then A's `feature/x` is yours to
create.

Only creation is supported. `git switch` does **not** check out the branch inside `app/`:

```console
$ git switch feature/x
Switched to branch 'feature/x'
$ git -C app status
HEAD detached from 0db5994
nothing to commit, working tree clean
```

We switch inside `app/` by hand, then work as usual:

```console
$ git -C app switch feature/x
Switched to branch 'feature/x'
$ echo x > app/x.txt
$ git -C app add x.txt
$ git -C app commit -q -m "app: feature x"
$ git add app
$ git commit -q -m "bump app: feature x"
```

One push creates the branch in B and in A:

```console
$ git push -u origin feature/x
Pushing submodule 'app'
To $LAB/B.git
 * [new branch]      feature/x -> feature/x
To $LAB/A.git
 * [new branch]      feature/x -> feature/x
branch 'feature/x' set up to track 'origin/feature/x'.
$ git -C "$LAB/B.git" branch --list
  feature/x
* main
$ git -C "$LAB/A.git" branch --list
  feature/x
* main
```

> 💡 **Why:** [Branches with the same name](git-multi-repo-sync-submodule-explanation.md#d5-paired-branches-our-own-scripts-not-submodulepropagatebranches)

## 12. Two branches bump `app/` to different commits (S8)

Alice has `push.recurseSubmodules=on-demand` but not `submodule.recurse`, so she runs
`git submodule update` after each switch. We bring her clone up to date:

```console
$ cd "$LAB/alice"
$ git pull -q
$ git submodule update
```

Branch `pa`: a change in `app/` and its bump:

```console
$ git switch -q -c pa
$ git -C app switch -q -c pa
$ echo pa > app/pa.txt
$ git -C app add pa.txt
$ git -C app commit -q -m "app: change on pa"
$ git add app
$ git commit -q -m "bump app on pa"
```

Branch `pb`, started from `main`: another change and its bump:

```console
$ git switch -q main
$ git submodule update
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
$ git switch -q -c pb
$ git -C app switch -q -c pb
$ echo pb > app/pb.txt
$ git -C app add pb.txt
$ git -C app commit -q -m "app: change on pb"
$ git add app
$ git commit -q -m "bump app on pb"
```

Merge `pa` into `main` (a fast-forward), then `pb`:

```console
$ git switch -q main
$ git submodule update
Submodule path 'app': checked out 'cd87b1f92b1f729f91cd485eb3212d841c66bb89'
$ git merge pa
Updating 91bb11c..98b1f97
Fast-forward
 app | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git submodule update
Submodule path 'app': checked out 'bc14ecb53aebd9e5627b3937a2e4090bfe912f19'
$ git merge pb
hint: Recursive merging with submodules currently only supports trivial cases.
hint: Please manually handle the merging of each conflicted submodule.
hint: This can be accomplished with the following steps:
hint:  - go to submodule (app), and either merge commit fabe8c4
hint:    or update to an existing commit which has merged those changes
hint:  - come back to superproject and run:
hint:
hint:       git add app
hint:
hint:    to record the above merge or update
hint:  - resolve any other conflicts in the superproject
hint:  - commit the resulting index in the superproject
hint:
hint: Disable this message with "git config set advice.submoduleMergeConflict false"
Failed to merge submodule app
CONFLICT (submodule): Merge conflict in app
Automatic merge failed; fix conflicts and then commit the result.
$ git status --short
UU app
```

The merge exits 1. Git does not merge the two B commits; we do it inside `app/`, on `main`:

```console
$ git -C app switch -q main
$ git -C app merge -q pa
$ git -C app merge -q pb -m "app: merge pa and pb"
$ git -C app log --oneline --graph -4
*   000b41f app: merge pa and pb
|\  
| * fabe8c4 app: change on pb
* | bc14ecb app: change on pa
|/  
* cd87b1f app: fix 4
```

We record the merged pointer, finish the merge of A, and push both:

```console
$ git add app
$ git commit -q --no-edit
$ git push origin main
Pushing submodule 'app'
To $LAB/B.git
   cd87b1f..000b41f  main -> main
To $LAB/A.git
   91bb11c..44c9d5e  main -> main
$ git -C "$LAB/B.git" log --oneline -1
000b41f app: merge pa and pb
```

Both changes are kept.

The two merges, one in each repository:

```mermaid
---
config:
  gitGraph:
    mainBranchName: "B/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "cd87b1f app: fix 4"
  branch pb
  checkout "B/main"
  commit id: "bc14ecb app: change on pa"
  checkout pb
  commit id: "fabe8c4 app: change on pb"
  checkout "B/main"
  merge pb id: "000b41f app: merge pa and pb" type: HIGHLIGHT
```

```mermaid
---
config:
  gitGraph:
    mainBranchName: "A/main"
    rotateCommitLabel: false
---
gitGraph TB:
  commit id: "91bb11c"
  branch pb
  checkout "A/main"
  commit id: "98b1f97 bump app on pa · app → bc14ecb"
  checkout pb
  commit id: "bump app on pb · app → fabe8c4"
  checkout "A/main"
  merge pb id: "44c9d5e merge pb · app → 000b41f" type: HIGHLIGHT
```

> 💡 **Why:** [Parallel work: conflicts on the pointer](git-multi-repo-sync-submodule-explanation.md#d7-closing-a-branch-merge-b-record-merge-a)

## 13. A rewrite of B (S5e), not reproduced

After force-pushing a rebased history of B, a fresh `git clone --recurse-submodules` of A still got the
files, because the local transport served the old, now unreachable commit. On a hosting service the
commit would disappear and old versions of A would fail to check out. This was **not reproduced**.

## 14. Setup for each clone of A

None of these settings travels with the repository (`.git/config` and `.git/hooks/` are not
versioned), so run them once in every clone of A, for example from a setup script kept in A:

```bash
git config submodule.recurse true                # pull, switch and push recurse into app/ (step 9)
git config push.recurseSubmodules on-demand      # explicit; implied by the line above (step 7)
git config submodule.propagateBranches true      # optional, experimental (step 11)
install -m 755 scripts/post-checkout .git/hooks/post-checkout   # the hook of step 10, kept in A
```

## What we observed

| Situation | Without settings | With the settings of step 14 |
|---|---|---|
| Push A after a commit in `app/` | A pushed, B not; fresh clones of A fail (step 6) | B pushed first, then A (7.2) |
| `app/` on a branch named differently from A's, or detached | Same silent failure | Push refused, exit 128, nothing lost (7.3, 7.4) |
| Pull a colleague's bump | `app/` stale; a later `commit -a` undoes the bump (step 8) | `app/` updated (9.1) |
| Switch A's branch with an uncommitted edit in `app/` | Edit kept | Edit **lost** if the file is the same in both pointers; refused otherwise (9.3) |
| New worktree | `app/` empty | `app/` empty without the hook; filled with it (step 10) |
| New branch | Created in A only | Created in A and `app/`, but `app/` must be switched by hand (step 11) |
| Two branches bump to different commits | Conflict, merged by hand inside `app/` (step 12) | Same |

## References

- [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [git-config: `submodule.recurse`, `submodule.propagateBranches`, `push.recurseSubmodules`](https://git-scm.com/docs/git-config)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
- [Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape](git-multi-repo-sync-submodule-explanation.md)
