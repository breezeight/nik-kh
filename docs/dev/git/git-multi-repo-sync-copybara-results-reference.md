---
title: "Git Multi-Repo Sync with Copybara: Commands and Results"
description: "Record of the Copybara configuration and commands run for exporting a private repository to a public one with rewritten messages, authors and secrets, and importing changes back, with the observed output and failures."
abstract: "Reference: the configuration and commands run in a sandbox for Copybara: a sanitizing export, history operations, the import workflow, the silent overwrite and the conflict markers on divergence, the undetected rewrite that duplicates history, and cost."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with Copybara: Commands and Results

## 📘 Purpose & Scope

The configuration and commands that were run, in order, to keep a private repository **A** and a public repository **B**
aligned with [Copybara](https://github.com/google/copybara) (`v20261026`), and what each printed. Copybara
runs as a job, not as a server. Fixture and sandbox:
[josh-filter page](git-multi-repo-sync-josh-filter-results-reference.md). Scenarios:
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

> [!WARNING]
> Two failure modes were found with exit code 0: an **undetected history rewrite** in A re-exports
> everything onto B (duplicate commits), and an `import` after both sides changed **silently overwrites**
> A's edit (or, with `merge_import`, commits conflict markers to `main`). Guard both in the job.

## Prerequisites

`nix shell nixpkgs#copybara` (Java is included), Git 2.56, `gitleaks`, fixture v1. A is a **bare hub**
repository (Copybara pushes to the import destination); B is bare.

## 1. The configuration (S2, S3)

```python
core.workflow(
    name = "export",
    origin = git.origin(url = "file:///…/A.git", ref = "main"),
    destination = git.destination(url = "file:///…/B.git", fetch = "main", push = "main"),
    origin_files = glob(["app/**"]),
    authoring = authoring.allowed(default = "Team <team@public.test>", allowlist = ["dev@public.test"]),
    mode = "ITERATIVE",
    transformations = [
        core.move("app", ""),
        core.transform([metadata.scrubber("(?s)^.*(spec|ADAIAD).*$", replacement = "app: update")], ignore_noop = True),
        core.transform([core.replace(before = "${t}", after = "REMOVED",
                         regex_groups = {"t": "ghp_[A-Za-z0-9]{36}"})], reversal = [], ignore_noop = True),
    ],
)
```

Three things failed first and are why the config looks like this:

- `core.replace` on a commit with nothing to replace is an **error** (no-op): wrap it in
  `core.transform([...], ignore_noop = True)`.
- Every transformation must be reversible: a regex replacement needs `reversal = []`.
- An empty destination needs `--force`.

```bash
copybara copy.bara.sky export --init-history --force --output-root="$LAB/cb-out"
copybara copy.bara.sky export                       # later runs
```

B got 5 commits and the tree check passed. Audit of a fresh clone: no `specs/`, no private words, author
emails `dev@public.test` and `team@public.test`, no token, `gitleaks` clean. **Two residues:** each B
commit carries `GitOrigin-RevId: <sha of the private commit in A>` (5 of 5 exist in A), and the committer
email is the one of whoever runs Copybara.

## 2. History operations (S4, S5a–d)

Incremental +1 (2.2 s); squash +1; cherry-pick +1; revert +1; tree check OK. A merge `--no-ff` gave +2 and
the topic commits were not kept. `export` exits **4** when there is nothing to migrate: treat 4 as success.

## 3. Reverse flow (S7, S11)

Add an `import` workflow with `origin` B, `destination` A (`destination_files = glob(["app/**"])`),
`core.move("", "app")` and `authoring.pass_thru`. Start it from B's previous tip:

```bash
copybara copy.bara.sky import --last-rev <sha-of-B-main-before-the-customer-commit> --force
```

A got **one** commit with the customer's author and `specs/` untouched. Running `export` again exited 4
and added nothing to B: no echo. **Do not use `--init-history` here**: it re-imported all of B's history
into A (+12 commits).

## 4. Conflict (S8)

A edited line 1 and B edited the same line. `import` exited 0 and A's `main.txt` started with
`customer-edit`: **the company's edit was overwritten**, though its commit is still in the history. With
`merge_import = True` in the import workflow the edit is not lost, but the file committed to A's `main`
contains `<<<<<<<` / `|||||||` / `>>>>>>>` markers, again with exit 0 and only a `WARN` in the log.

## 5. A rewrite of synced history (S5e) and a lost label (S9)

After force-pushing a rebased history of A and adding a commit, `export` exited 0. B grew by 6 commits:
the **whole rewritten history was exported again**, so `app: initial` and four more subjects appear
twice, while the tree stayed equal. `--last-rev` afterwards found nothing to do. When the newest B
commit lost its label, the next `export` still migrated only the new change.

## 6. Cost (S10)

`--init-history` took 112 s for 200 migrated commits (about 0.56 s each); an incremental run took 2.2 s,
a run with nothing new 1.5 s. 5000 commits were not measured; a linear estimate is about half an hour.

## References

- [Copybara](https://github.com/google/copybara)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
