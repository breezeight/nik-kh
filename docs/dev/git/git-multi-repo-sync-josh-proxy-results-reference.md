---
title: "Git Multi-Repo Sync with josh-proxy (a server): Commands and Results"
description: "Record of the commands run for serving a filtered view of a private repository with josh-proxy, so customers can clone and push, with the observed output and what the server adds in risk and operations."
abstract: "Reference: the commands run in a sandbox for running josh-proxy against an HTTP upstream, cloning the view, pushing back, handling a conflict, losing the cache, and the extra exposure (all refs, a mirror of the private repo, untested authentication)."
type: reference
date: 2026-12-01 00:00:00 +0100
categories: ["Git", "Architecture"]
---

# Git Multi-Repo Sync with josh-proxy (a server): Commands and Results

## 📘 Purpose & Scope

This page records the commands that were run to serve a filtered view of the private repository **A** with
`josh-proxy`, so that customer developers clone the view and push to it, and what each command
printed when it was run. It covers only what is specific to the server. The fixture, the filter and
the leak audit are in
[Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md),
which also shows a way to do two-way flow **without** a server. Scenarios S7, S8, S9 and S11 of
[Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md).

> [!IMPORTANT]
> **`josh-proxy` is a server.** It is a long-running HTTP process that you must host, secure and keep
> alive. Its cache holds a **full mirror of A, `specs/` included**, so the host must be as private as A.
> In the lab it ran **without authentication**, so anyone who could reach it could clone the view and
> push. The `--require-auth` option exists and was **not tested**. It also serves **every ref** of A.
> Choose it only if customers must push straight into a view; otherwise the no-server flow is simpler.

## Prerequisites

- Josh `26.05.08` (`josh-proxy`), from `nix shell nixpkgs#josh`, and the sandbox and fixture of the
  [josh-filter page](git-multi-repo-sync-josh-filter-results-reference.md) (sections "Prerequisites" and 1).
- A repository A that is **served over HTTP(S)**, see the next section.

## 1. Run the proxy

`josh-proxy` is a server process that listens on a port and speaks Git over HTTP. It serves filtered views as virtual repositories and maps pushes back to A. It keeps a cache (`--local`) with a mirror of A, so the host must be as private as A. In the lab it ran **without authentication**; the `--require-auth` option exists and was not tested.

**It accepts only an HTTP(S) upstream.** `--remote file://…` or a path fails with
`error: invalid value for one of the arguments`. Serve A over HTTP first. A real hosting service
does this; in the lab a small script around `git http-backend` was used, with A as a bare repository
(`http.receivepack` enabled).

```bash
josh-proxy --remote http://127.0.0.1:8124 --local "$LAB/cache" --port 8123 --no-background
curl http://127.0.0.1:8123/version                       # Version: r26.05.08
git ls-remote http://127.0.0.1:8123/A.git:/app.git       # the view of A.git filtered by :/app
```

The view URL is `<proxy>/<repo>.git:<filter>.git`. Inside the view, files are at the root:
`main.txt`, not `app/main.txt`.

**Reverse flow (S7).** A customer developer clones the view, commits and pushes:

```bash
git clone http://127.0.0.1:8123/A.git:/app.git cust && cd cust
echo cust1 > cust.txt && git add -A && git commit -m "customer: add feature"
git push origin HEAD:main
# remote:  4c1f379..433472a  JOSH_PUSH -> main
```

In A: one new commit, author `Customer Dev <dev@client.test>`, path `app/cust.txt`, and the tree of
`specs/` unchanged.

**Round trip (S11).** A fresh clone of the view after the push has the same HEAD SHA as the
customer's clone (`234ae60`) and the same commit count: no echo commit.

**Conflict (S8).** The company edits line 1 of `app/main.txt` in A; the customer edits the same line
in the view:

```bash
git push origin HEAD:main                 # ! [rejected] (fetch first), exit 1
git pull --no-rebase --no-edit origin main   # CONFLICT (content): Merge conflict in main.txt
# resolve in the customer clone, commit, then:
git push origin HEAD:main                 # JOSH_PUSH -> main
```

In A both edits are kept, both commits are in the history, and `specs/` is untouched.

## 2. Lost state (S9)

Stop the proxy and start it with an **empty** cache directory: the view had the
same SHA before and after (`7ded2f9`), and a push from the customer still worked. An interrupted
sync was not tested.

## 3. What the proxy adds in exposure

| Exposure | Seen as | Mitigation to test |
|---|---|---|
| Every ref of A is served | `git ls-remote` on the view listed `refs/heads/specs/customer-x` and `refs/tags/private-roadmap-2027` | Restrict the refs that are exposed; not yet tested |
| Full mirror of A in `--local` | `cache/mirror` holds all of A, including `specs/` | Host it with the same access rules as A |
| No authentication in the lab | Any client that reached the port could clone and push | Test `--require-auth` and how it relays credentials |
| Upstream must be HTTP(S) | `file://` refused | Serve A over HTTP, as a hosting service does |

The content, message, email and secret leaks of the
[josh-filter page](git-multi-repo-sync-josh-filter-results-reference.md) apply here too: the view is the same.

## References

- [Josh (Just One Single History)](https://github.com/josh-project/josh)
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git-multi-repo-sync-josh-filter-results-reference.md)
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git-multi-repo-sync-test-protocol-reference.md)
- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git-multi-repo-sync-explanation.md)
