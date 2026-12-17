# Git Index

## Multi-repository

- [Git Multi-Repo Sync: Keeping a Private Repo and a Public Repo Aligned](git/git-multi-repo-sync-explanation.md): A conceptual comparison of the main ways to keep a private repository in sync with a customer-facing one: what each tool does to history, which direction it supports, and where private data can leak.
- [Git Multi-Repo Sync: Test Protocol and Results Matrix](git/git-multi-repo-sync-test-protocol-reference.md): Reference for the test sequence (fixture, 11 scenarios, pass criteria) applied identically to submodules, subtree, git-subrepo, Josh, git filter-repo and Copybara, with the observed results per tool.
- [Git Multi-Repo Sync with josh-filter (no server): Commands and Results](git/git-multi-repo-sync-josh-filter-results-reference.md): Reference: the commands run in a sandbox for one-way projection, incremental sync, history operations, the reverse flow with --reverse (including its silent data-loss case), cost, and the leaks Josh does not stop. No server needed.
- [Git Multi-Repo Sync with josh-proxy (a server): Commands and Results](git/git-multi-repo-sync-josh-proxy-results-reference.md): Reference: the commands run in a sandbox for running josh-proxy against an HTTP upstream, cloning the view, pushing back, handling a conflict, losing the cache, and the extra exposure (all refs, a mirror of the private repo, untested authentication).
- [Git Multi-Repo Sync with git subtree: Commands and Results](git/git-multi-repo-sync-subtree-results-reference.md): Reference: the commands run in a sandbox for git subtree: one-way projection, history operations, the --rejoin needed for two-way flow and the pollution it causes, rewrite detection, cost, and the leaks it does not stop.
- [Git Multi-Repo Sync with git-subrepo: Commands and Results](git/git-multi-repo-sync-subrepo-results-reference.md): Reference: the commands run in a sandbox for git-subrepo: init and push, history operations, pull, the conflict workflow, rewrite detection, the metadata commit it adds to A on every sync, and why it was too slow on a long history.
- [Git Multi-Repo Sync with git filter-repo: Commands and Results](git/git-multi-repo-sync-filter-repo-results-reference.md): Reference: the commands run in a sandbox for git filter-repo: the only tool here that removes messages, emails and secrets from history, deterministic re-runs as one-way sync, history operations, cost, and why a commit cannot come back without changing SHA.
- [Git Multi-Repo Sync with Copybara: Commands and Results](git/git-multi-repo-sync-copybara-results-reference.md): Reference: the configuration and commands run in a sandbox for Copybara: a sanitizing export, history operations, the import workflow, the silent overwrite and the conflict markers on divergence, the undetected rewrite that duplicates history, and cost.
- [Git Multi-Repo Sync with Git Submodules: Decisions for the A-Mounts-B Shape](git/git-multi-repo-sync-submodule-explanation.md): Decision record for the A-mounts-B submodule shape: options evaluated, decisions and implementation plan for publishing, keeping app/ on the pointer, worktrees, paired branches, commit messages, closing branches, history rewrites and setup.
- [Git Multi-Repo Sync with Git Submodules: A Hands-On Tutorial](git/git-multi-repo-sync-submodule-tutorial.md): Tutorial: in a reproducible sandbox we build the A-mounts-B shape with Git submodules: nothing is copied, B knows nothing about A, customer commits stay in B and A only records a pointer, at the price of two separate repositories.

### Git Submodules
see Addictive internal docs

### Git Subtree
