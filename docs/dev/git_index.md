# Git Index

## Multi-repository

- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git/git-multi-repo-sync-explanation.md): A conceptual comparison of the main ways to keep a private repository in sync with a customer-facing one: what each tool does to history, which direction it supports, and where private data can leak.
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git/git-multi-repo-sync-test-protocol-reference.md): Reference for the test sequence (fixture, 11 scenarios, pass criteria) applied identically to submodules, subtree, git-subrepo, Josh, git filter-repo and Copybara, with the observed results per tool.
- [How to Sync a Private Repo and a Public Repo with josh-filter (no server)](git/git-multi-repo-sync-josh-filter-howto.md): Step-by-step commands, run in a sandbox, for one-way projection, incremental sync, history operations, the reverse flow with --reverse (including its silent data-loss case), cost, and the leaks Josh does not stop. No server needed.
- [How to Sync a Private Repo and a Public Repo with josh-proxy (a server)](git/git-multi-repo-sync-josh-proxy-howto.md): Step-by-step commands, run in a sandbox, for running josh-proxy against an HTTP upstream, cloning the view, pushing back, handling a conflict, losing the cache, and the extra exposure (all refs, a mirror of the private repo, untested authentication).
- [How to Sync a Private Repo and a Public Repo with git subtree](git/git-multi-repo-sync-subtree-howto.md): Step-by-step commands, run in a sandbox, for git subtree: one-way projection, history operations, the --rejoin needed for two-way flow and the pollution it causes, rewrite detection, cost, and the leaks it does not stop.
- [How to Sync a Private Repo and a Public Repo with git-subrepo](git/git-multi-repo-sync-subrepo-howto.md): Step-by-step commands, run in a sandbox, for git-subrepo: init and push, history operations, pull, the conflict workflow, rewrite detection, the metadata commit it adds to A on every sync, and why it was too slow on a long history.
- [How to Publish a Sanitized Projection of a Private Repo with git filter-repo](git/git-multi-repo-sync-filter-repo-howto.md): Step-by-step commands, run in a sandbox, for git filter-repo: the only tool here that removes messages, emails and secrets from history, deterministic re-runs as one-way sync, history operations, cost, and why a commit cannot come back without changing SHA.
- [How to Sync a Private Repo and a Public Repo with Copybara](git/git-multi-repo-sync-copybara-howto.md): Step-by-step configuration and commands, run in a sandbox, for Copybara: a sanitizing export, history operations, the import workflow, the silent overwrite and the conflict markers on divergence, the undetected rewrite that duplicates history, and cost.
- [How to Keep a Private Repo and a Public Repo Separate with Git Submodules](git/git-multi-repo-sync-submodule-howto.md): Step-by-step commands, run in a sandbox, for the A-mounts-B shape with Git submodules: nothing is copied, B knows nothing about A, customer commits stay in B and A only records a pointer, at the price of two separate repositories.

### Git Submodules
see Addictive internal docs

### Git Subtree
