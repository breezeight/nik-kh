---
title: "Git Multi-Repo Sync with josh-filter (no server): Commands and Results"
description: "Record of the commands run for projecting a private repository into a public one with the josh-filter command line, one way and in reverse, with the observed output and the failures found."
abstract: "Reference: the commands run in a sandbox for one-way projection, incremental sync, history operations, the reverse flow with --reverse (including its silent data-loss case), cost, and the leaks Josh does not stop. No server needed."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with josh-filter (no server): Commands and Results

## 📘 Purpose & Scope

This page records the commands that were run, in order, to keep a private repository **A** (with `app/` and
`specs/`) and a public repository **B** (with `app/` only) aligned with the
[Josh](https://github.com/josh-project/josh) **command line**, `josh-filter`, together with what each
command printed when it was run. Nothing here needs a server: it can run as a CI or scheduled job on
a machine that can read A. It follows the scenarios S1–S11 of
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

The other way to use Josh, the `josh-proxy` **server**, is in
[Git Multi-Repo Sync with josh-proxy (a server): Commands and Results](git-multi-repo-sync-josh-proxy-results-reference.md),
which builds on the fixture and commands of this page. For why one tool or another, see
[Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md).

> [!WARNING]
> Josh filters **file content only**. In these runs a private ticket in a commit message, an internal
> author email and a secret committed and later removed all reached the public side, and a reverse
> applied after both sides changed silently lost a commit. Read "What Josh does not stop" before
> publishing anything.

## Prerequisites

- Josh `26.05.08` (`josh-filter`), from nixpkgs:
  `nix shell nixpkgs#josh`. Nix needs flakes enabled (`--extra-experimental-features 'nix-command flakes'`).
- Git 2.56 and `gitleaks` for the leak audit.
- A sandbox with its own Git configuration, so nothing touches your real settings or signing:

```bash
export LAB=/path/to/a/scratch/dir
cat > "$LAB/gitconfig" <<'EOF'
[user]
	name = Lab User
	email = lab@example.test
[init]
	defaultBranch = main
[commit]
	gpgsign = false
EOF
export GIT_CONFIG_GLOBAL="$LAB/gitconfig" GIT_CONFIG_SYSTEM=/dev/null
```

Each run below uses a new, empty directory, so nothing has to be deleted between runs.

## 1. Build the fixture (S1)

Repository A with public and private paths, a mixed commit whose message names a private ticket, a
secret added and then removed, a private tag and a private branch, and an internal author email:

```bash
mkdir "$LAB/A" && cd "$LAB/A" && git init -q && mkdir app specs
c(){ git add -A; GIT_AUTHOR_NAME="$2" GIT_AUTHOR_EMAIL="$3" git commit -qm "$1"; }
echo v1 > app/main.txt;                                  c "app: initial" "Public Dev" dev@public.test
echo SECRET-SPEC-1 > specs/spec.md;                      c "specs: add spec for the payments feature" "Internal" nicola@internal.test
echo "GITHUB_TOKEN=ghp_1A2b3C4d5E6f7G8h9I0jKlMnOpQrStUvWxYz" > app/config.env
                                                         c "app: add config" "Public Dev" dev@public.test
echo "GITHUB_TOKEN=" > app/config.env;                   c "app: remove token from config" "Public Dev" dev@public.test
echo v2 >> app/main.txt; echo SECRET-SPEC-2 >> specs/spec.md
                                                         c "mixed: app v2 and spec update (see ADAIAD-999)" "Internal" nicola@internal.test
git tag -a private-roadmap-2027 -m roadmap; git branch specs/customer-x
echo v3 >> app/main.txt;                                 c "app: v3" "Public Dev" dev@public.test
```

The token is a fake with a realistic shape. A sequential fake such as `ghp_aBcD…0123456789` is
**ignored by `gitleaks`** because of its low entropy, so use a random-looking one.

## 2. Project `app/` into B (S2)

`:/app` selects the `app/` directory and makes it the root of the view:

```bash
josh-filter ":/app" --update refs/josh/pub HEAD
git init -q --bare "$LAB/B.git"
git push "$LAB/B.git" refs/josh/pub:refs/heads/main
```

Tree check (the tree of B must equal `app/` of A):

```bash
git rev-parse HEAD:app                 # 023eba439a…
git -C "$LAB/B.git" rev-parse 'main^{tree}'   # 023eba439a…  -> identical
```

B has 5 commits against 6 in A: the commit that touched only `specs/` is gone. To keep the `app/`
prefix instead, use `:exclude[::specs/]`.

## 3. Audit B for leaks (S3)

Always on a **fresh clone**:

```bash
git clone -q "$LAB/B.git" "$LAB/B-clone" && cd "$LAB/B-clone"
git log --all --name-only --format= | grep -c '^specs/'          # 0
git rev-list --objects --all | cut -d' ' -f1 | git cat-file --batch | grep -ac SECRET-SPEC   # 0
git log --format='%ae | %s'
gitleaks detect --source . --no-banner -v
```

Observed: no `specs/` path and no private blob, **but**:

```
nicola@internal.test | mixed: app v2 and spec update (see ADAIAD-999)
...
RuleID: github-pat   Secret: ghp_1A2b…   -> leaks found: 1
```

## 4. Incremental sync (S4)

Run the same filter again and push without force:

```bash
echo v4 >> app/main.txt && git commit -qam "app: v4"
josh-filter ":/app" --update refs/josh/pub HEAD
git push "$LAB/B.git" refs/josh/pub:refs/heads/main
#   851ffbf..6912bf6  refs/josh/pub -> main    (fast-forward, B +1 commit, tree check OK)
```

The same filter on the same history always gives the same SHA, so no marker is stored.

## 5. History operations in A (S5a–S5e)

For each case, run `josh-filter` and the push above, then the tree check.

| Case | Operation in A | Result in B |
|---|---|---|
| S5a | `git merge --squash topic && git commit` (topic had 2 commits) | +1 commit, fast-forward, tree OK |
| S5b | `git cherry-pick side` | +1 commit, fast-forward, tree OK |
| S5c | `git merge --no-ff topic2` (2 commits, `main` also moved on another file) | +4 commits (2 topic, 1 main, 1 merge), each topic commit once, tree OK |
| S5d | `git revert HEAD~1` | +1 commit, fast-forward, tree OK |

If the commits of a topic edit the same lines as `main`, the merge in A conflicts: that is Git, not
Josh.

**S5e, rewrite an already-synced commit.** Simulated with a rebase that changes every SHA:

```bash
GIT_COMMITTER_DATE="2030-01-01T00:00:00" git rebase -f --root
josh-filter ":/app" --update refs/josh/pub HEAD ; echo $?     # 0, no warning
git push "$LAB/B.git" refs/josh/pub:refs/heads/main
#  ! [rejected]  refs/josh/pub -> main (non-fast-forward)        push exit 1, B unchanged
```

Josh does not detect the rewrite; Git refuses the push. The explicit recovery is a forced update
that only succeeds if B is still where you expect:

```bash
git push --force-with-lease=main:<old-B-head> "$LAB/B.git" refs/josh/pub:refs/heads/main
# + 9cb33f9...cf4539e  (forced update)      tree check OK
```

Everyone who cloned B must re-clone, because B's history changed.

## 6. Run from a linked worktree (S6)

```bash
git worktree add ../A-wt -b wtb main
cd ../A-wt && echo w1 >> app/main.txt && git commit -qam "app: from worktree"
josh-filter ":/app" --update refs/josh/pub HEAD        # exit 0
git push "$LAB/B.git" refs/josh/pub:refs/heads/main     # fast-forward, +1 commit, tree OK
```

## 7. Two-way flow: `josh-filter --reverse` (S7, S8, S11)

B is an ordinary repository and customers push to it directly. A job on a machine that can read A
(CI or a scheduled task) does both directions with the command line only.

**Forward**, A → B, as in section 2: `josh-filter ":/app" --update refs/josh/pub HEAD`, then push
`refs/josh/pub` to B.

**Reverse**, B → A. Fetch B's `main` into the view ref, then apply the filter in reverse onto A's
`main`:

```bash
git fetch ../B.git main:refs/josh/pub-new
josh-filter ":/app" --update refs/josh/pub-new --reverse --check-roundtrip refs/heads/main
```

Observed (S7, S11): exit 0; A got **one** new commit, author `Customer Dev <dev@client.test>`, path
`app/cust.txt`; `specs/` unchanged. Projecting A again gave exactly B's `main` (`cd806c3`), so
pushing it to B is a no-op: no echo commit.

> [!CAUTION]
> **If A and B both changed since the last sync, `--reverse` silently loses A's change.**
> A had an unsynced commit editing line 1 of `app/main.txt`; B had a customer commit editing the same
> line. Applying `--reverse` onto A's `main` exited **0 with no warning** and moved `main` so that the
> company commit was no longer in its history (`company: edit` count 0, only the customer edit was left).
> The lost commit is recoverable only from the reflog or a saved SHA.

**Procedure that worked (S8).** Resolve the divergence in B's space first, then reverse:

```bash
# 1. in A: project A's current main to a view
josh-filter ":/app" --update refs/josh/pubA main
# 2. in a clone of B: merge A's view into B, resolve the conflict, push B
git fetch ../A refs/josh/pubA:refs/remotes/viewA && git merge refs/remotes/viewA   # CONFLICT -> fix, commit
git push origin HEAD:main
# 3. in A: remember main, fetch B, reverse, then GUARD
old=$(git rev-parse main)
git fetch ../B.git main:refs/josh/pub-new
josh-filter ":/app" --update refs/josh/pub-new --reverse --check-roundtrip refs/heads/main
git merge-base --is-ancestor "$old" main || git update-ref refs/heads/main "$old"   # undo if history was lost
```

Observed on a clean diverged state: the guard passed (old `main` is an ancestor of the new one), both
commits kept, `app/main.txt` started with `customer-edit` then `company-edit`, `specs/` untouched,
and the view of A equal to B's `main`. **Always keep the guard**: `--reverse` does not refuse a
non-fast-forward result by itself.

## 8. Cost (S10)

On a generated history of 5000 commits (a third touching `specs/`):

| Command | Time |
|---|---|
| `josh-filter ":/app"` cold, no cache | 2.5 s (view of 3334 commits) |
| same, warm | 0.06 s |
| after one new commit | 0.05 s |
| `git subtree split --prefix=app` (for comparison), first run and re-run | about 190 s each |

## What Josh does not stop

The first three rows reached the public side in the runs above; the row about silent loss is a data-loss risk on the private side:

| Leak | Seen as | Mitigation to test |
|---|---|---|
| Private text in a commit message | `mixed: … (see ADAIAD-999)` in B | Rewrite messages before publishing, or use a tool that can (Copybara) |
| Internal author email | `nicola@internal.test` in B | Rewrite identities with `git filter-repo --mailmap`, or Copybara |
| Secret committed and later removed | `gitleaks` finds it in B's history | Never publish history that contained it; scan before every push |
| Silent loss of an unsynced commit in A (not a leak, a data-loss risk) | `josh-filter --reverse` moved `main` with exit 0 when A and B had diverged | Resolve in B's space first and keep the ancestor guard (section 8) |

Private branch and tag names did not reach B in these runs: `josh-filter` projects only the ref you give it, and you choose which refs to push. `josh-proxy` behaves differently (see the proxy page).

## References

- [Josh (Just One Single History)](https://github.com/josh-project/josh)
- [Git Multi-Repo Sync with josh-proxy (a server): Commands and Results](git-multi-repo-sync-josh-proxy-results-reference.md)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
- [gitleaks](https://github.com/gitleaks/gitleaks)
