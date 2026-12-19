---
title: "Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned"
description: "How subtree, submodules, git-subrepo, Josh, git filter-repo and Copybara project history between a private and a customer-facing repository, and how to check that nothing private leaks."
abstract: "A conceptual comparison of the main ways to keep a private repository in sync with a customer-facing one: what each tool does to history, which direction it supports, and where private data can leak."
type: explanation
date: 2026-11-30 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned

## 📘 Purpose & Scope

This page explains the options for keeping **two repositories in sync when one of them must not
expose everything the other contains**: for example a private repository that holds specifications
and internal material, and a customer-facing repository that holds the application code.

It covers:

- the shape of the problem and the questions that decide the approach;
- how Git submodules, `git subtree`, `git-subrepo`, Josh, `git filter-repo` and Copybara work, and
  what each one does to history;
- the places where private data can leak, and how to check for them;
- how to recover when a synchronization fails.

It does not give the commands for each tool (those are in one reference page per tool, and in a
tutorial for submodules), and
it is not a benchmark.

> [!NOTE]
> **Status of this page.** The concepts below were written first and then checked in a sandbox. The
> test sequence and every observed result are in
> [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md),
> with one reference page per tool and a tutorial for submodules. Where a result contradicts a first expectation, the text here says so.
> Not tested: an interrupted sync, the authentication of `josh-proxy`, and 5000-commit runs of Copybara.

## The shape of the problem

Two repositories, **A** (private) and **B** (customer-facing). Some content must exist only in A.
Some content must reach B. Three questions decide everything else:

| Question | Why it matters |
|---|---|
| Which direction does content flow? | One-way (A → B) is far simpler than two-way, because there is no conflict to resolve across the boundary |
| Does B need A's history? | Preserving history keeps authorship and `git blame`, but every preserved commit is a place where private data can hide |
| Who can read what? | Anything reachable from B (commits, tags, notes, submodule URLs) is readable by everyone with access to B |

Two shapes cover most cases:

- **A is a superset of B.** The private repo contains everything; B is a filtered projection of A
  (some paths only). Content flows A → B, and customer changes come back by pull request.
- **A and B are separate, A mounts B.** A contains a copy or a link to B and adds private material
  next to it. B never knows about A.

The second shape leaks the least, because B has no reference to A at all.

## The tools

### Git submodules

A submodule records **a pointer** (repository URL and a commit SHA) inside the parent repository.
No history is merged: the parent only stores which commit of the other repository to check out.

- Direction: either, but changes are made in the submodule's own repository and the parent bumps
  the pointer.
- Leak risk: if the *public* repo references a *private* submodule, the URL and the commit SHAs are
  visible, and clones fail for anyone without access. The reverse (private parent, public
  submodule) is fine.
- Fit: good for *A mounts B*. Poor for projecting part of A into B.

How this shape behaves day to day, and the practice we adopt for it, is recorded in
[Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape](git-multi-repo-sync-submodule-explanation.md).

### `git subtree`

`git subtree` (shipped in Git's `contrib/`) copies another repository's content into a
**subdirectory** of the host, and can extract a subdirectory back out.

- `add` / `pull` bring an external repository in, optionally squashed into one commit.
- `split` rebuilds a history that contains only the commits touching a subdirectory, which you can
  push to another repository.
- Direction: both, but a `split` produces *synthetic* commits whose SHAs differ from the
  originals, and later merges rely on markers it leaves in commit messages.
- Fit: A → B projection of a single directory; occasional two-way flow.

### `git-subrepo`

`git-subrepo` is a Bash tool with a model similar to subtree, but simpler to use: a subdirectory
tracks a remote and stores its state in a `.gitrepo` file inside that directory.

- `clone`, `pull` and `push` move content, and each pull is recorded as a single commit.
- Direction: both. Less history is preserved than with subtree, which also means fewer places for
  private data to hide.
- Fit: teams that want subtree's result with fewer sharp edges.

### Josh (Just One Single History)

Josh serves **filtered views of a repository as virtual repositories**. A filter such as a path
selection defines a view; the view's history is computed deterministically from the original.

- Direction: both. Because the filter is deterministic, pushing to the view maps back to the
  original, so A and B can be kept aligned without markers.
- Cost: `josh-proxy` is a **server** that must be hosted, secured and kept running, and it holds a
  full mirror of the private repository. It is optional: `josh-filter` on the command line projects
  one way and, with `--reverse`, brings changes back, but a reverse applied after both sides
  changed can silently lose a commit. The two modes have their own reference pages:
  [josh-filter (no server)](git-multi-repo-sync-josh-filter-results-reference.md) and
  [josh-proxy (a server)](git-multi-repo-sync-josh-proxy-results-reference.md).
- Fit: monorepo ↔ several public projections, when two-way flow is really needed.

### `git filter-repo`

`git filter-repo` **rewrites history** in place: it removes paths, extracts a subdirectory, or
rewrites names and messages. It is the recommended replacement for `git filter-branch`.

- It is *not* a synchronization tool. Every run changes commit SHAs, so it suits a one-off
  extraction or cleaning a repository, not a continuous flow.
- Use it to create the first version of B from A, or to remove material that must never have been
  committed.
- After a rewrite, every clone and fork of the old history still contains the removed data.

### Copybara

Copybara (Google) **transforms and moves code between repositories** according to a configuration
file (`copy.bara.sky`): an origin, a destination, path filters and transformations.

- Direction: one-way per workflow; a reverse workflow can be defined for contributions.
- It records the origin revision in a label on each destination commit (`GitOrigin-RevId`), so a
  later run knows where to continue.
- It can rewrite author information, drop or replace text, and squash or keep individual changes.
- Fit: A → B with strong control over what is exposed; the usual choice when B is a curated
  projection.

## Comparison

| Tool | Moves history | Direction | Needs a server | Main strength | Main risk |
|---|---|---|---|---|---|
| Submodule | No (pointer) | Either | No | Simple, clear boundary | URL and SHAs visible to B's readers |
| `git subtree` | Yes (synthetic) | Both | No | No extra tooling | Slow and fragile on long histories |
| `git-subrepo` | Squashed per pull | Both | No | Easy to use | Extra Bash tool to install |
| Josh | Yes (deterministic) | Both | Yes (or CLI) | Two-way without markers | Operating the proxy |
| `git filter-repo` | Rewrites it | One-off | No | Removes data from history | Changes every SHA |
| Copybara | Optional | One-way per workflow | No | Fine control of what is exposed | Configuration language to learn |

What the tests showed, beyond the table:

- **Content filtering is not sanitizing.** Josh, `git subtree` and `git-subrepo` copy commit messages,
  author emails and old file versions unchanged. Only `git filter-repo` (mailmap, text replacement, message
  callback) and Copybara (`authoring`, `metadata.scrubber`, `core.replace`) produced a B with no private
  text, one author identity and no secret in history.
- **Squash, cherry-pick and revert were harmless** everywhere. Flattening differs on merge commits:
  `git-subrepo` and Copybara did not keep the commits of a merged topic branch.
- **Worktrees worked with every tool.** With submodules, `app/` stays empty in a new worktree until
  `git submodule update --init` runs, by hand or from a `post-checkout` hook
  ([details](git-multi-repo-sync-submodule-explanation.md#d4-worktrees-initialized-by-a-hook-sharing-apps-objects)); `git filter-repo` never runs in
  A at all.
- **A rewrite of already-synced history** was detected by `git subtree` and `git-subrepo`, refused by Git
  for Josh and `git filter-repo`, and **not detected at all by Copybara**, which re-exported the whole
  history onto B.
- **Two-way flow is where each tool hurts**: Josh `--reverse` can drop an unsynced commit, Copybara
  `import` can overwrite it, `git subtree` needs `--rejoin` and duplicates history in A, `git-subrepo`
  loses the customer's attribution, and `git filter-repo` cannot take a commit back without it returning
  under a new SHA.

## Where private data can leak

Moving the files is the easy part. Private data usually leaks through something other than the
files.

| Surface | What can leak | Check |
|---|---|---|
| History | A file removed in a later commit is still in earlier ones | `git log --all --stat` on a fresh clone of B |
| Commit metadata | Author emails, messages, ticket identifiers, branch and tag names | `git log --all --format='%ae %s'`, `git tag -l`, `git branch -a` |
| Git objects | Objects left over after a rewrite, shared object stores, forks | Fresh `git clone` (not a copy of the directory), then `git rev-list --objects --all` |
| Pointers | Submodule URLs, `.gitmodules`, subtree and subrepo markers naming A | Search B for A's name and URL |
| Configuration | CI files, scripts and issue templates copied from A | Review the diff of the first sync as a whole |

Always check B by **cloning it fresh** and searching that clone, never the working directory that
did the sync. Add an automated step that fails the sync if the fresh clone contains a forbidden
path or pattern.

## Recovering from a failed synchronization

A sync is safe to repeat if it knows the last point it reached.

1. **Find the last synced point**: the `GitOrigin-RevId` label (Copybara), the `.gitrepo` file
   (`git-subrepo`), the subtree marker, or the last pushed SHA of the filtered view (Josh).
2. **Do not force-push to B** to fix a bad sync. Sync to a branch and merge it by pull request, so
   a bad run can be discarded.
3. **Re-run from the recorded point.** If the marker is lost, rebuild it from the last known good
   state of B rather than guessing.
4. **If private data reached B**, treat it as leaked: rotate anything secret first, then rewrite
   history with `git filter-repo` and ask everyone to re-clone. Removing a commit does not recall
   copies that were already fetched.

## Choosing

The choice follows from three questions: must B be free of private text (S3), do people outside the
company push to B, and must a change to code and specifications be atomic.

- **Customers push to B and atomic changes across code and specifications are not needed:** use the
  other shape. Keep the code in B and mount B in the private repository as a **submodule**. Nothing is
  copied, B knows nothing about A, customer commits stay in B and A only records a pointer. The price is
  that a change touching both is two commits in two repositories.
- **A projection is needed (A is a superset, B a filtered copy):**
  - if messages, emails and secrets must not reach B, only **Copybara** and **`git filter-repo`** can
    guarantee it. `git filter-repo` is the simplest and fastest (0.8 s on 5000 commits) but is one-way: a
    commit made in B cannot come back without changing SHA. **Copybara** supports both directions but needs
    guards against a rewrite of A, against `import` overwriting, and it is slow on long histories.
  - if the discipline "no private text in the messages of commits that touch `app/`, no secret in `app/`"
    is acceptable, **Josh** (`josh-filter` in a job, `--reverse` with a guard) is fast and has the cleanest
    two-way behaviour. `josh-proxy` adds a server to host and secure; it is only needed when customers must
    push straight into a view.
- **Not recommended from these tests:** `git subtree` (a slow first split; `--rejoin` duplicates history
  in A) and `git-subrepo` (a metadata commit in A on every sync, attribution lost on pull, and over 8
  minutes for a first push on 5000 commits).

## Application

The case that prompted this study: ADAIAD-78,
[Research a Git Multi-Repository Strategy to Protect Proprietary AI Specifications While Keeping
Them in Sync with Customer-Facing Application Code](https://linear.app/addictivedev/issue/ADAIAD-78).
Company details live in the issue tracker, not here.

For the context of spec-driven AI development this work serves, see
[AI-Assisted Development (AIAD) VS Vibe coding](../ai/aiad-vs-vibe-coding.md).

## References

- [Git subtree](https://github.com/git/git/tree/master/contrib/subtree)
- [git-subrepo](https://github.com/ingydotnet/git-subrepo)
- [Josh (Just One Single History)](https://github.com/josh-project/josh)
- [git-filter-repo](https://github.com/newren/git-filter-repo)
- [Copybara](https://github.com/google/copybara)
- [AI-Assisted Development (AIAD) VS Vibe coding](../ai/aiad-vs-vibe-coding.md)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync with git subtree: Commands and Results](git-multi-repo-sync-subtree-results-reference.md)
- [Git Multi-Repo Sync with git-subrepo: Commands and Results](git-multi-repo-sync-subrepo-results-reference.md)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
- [Git Multi-Repo Sync with josh-proxy (a server): Commands and Results](git-multi-repo-sync-josh-proxy-results-reference.md)
- [Git Multi-Repo Sync with git filter-repo: Commands and Results](git-multi-repo-sync-filter-repo-results-reference.md)
- [Git Multi-Repo Sync with Copybara: Commands and Results](git-multi-repo-sync-copybara-results-reference.md)
- [Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape](git-multi-repo-sync-submodule-explanation.md)
- [Git Multi-Repo Sync with Git Submodules: A Hands-On Tutorial](git-multi-repo-sync-submodule-tutorial.md)
