## 1. Repository-local setup

- [x] 1.1 Add the private npm manifest and generate its lockfile. Verify the manifest and lockfile both record `@fission-ai/openspec` at exactly `2.4.1` and that the manifest declares the Node.js minimum.
- [x] 1.2 Extend `just install` and document the prerequisites, combined setup command, and local executable in `DEVELOPMENT.md`. Verify `just --dry-run install` shows Python sync, locked npm install, and Git hooks setup.

## 2. Integration checks

- [x] 2.1 Run `just install` in a clean checkout with the documented prerequisites. Verify the local OpenSpec executable reports `2.4.1`, Zensical reports the version in `uv.lock`, Git uses `.githooks`, and `package-lock.json` is byte-for-byte identical afterward.
- [x] 2.2 Verify the local CLI recognizes this checkout with `./node_modules/.bin/openspec list --json`. Run `just check-strict` before archiving.

## 3. Optional shell integration

- [x] 3.1 Add and document the `.envrc` for OpenSpec. In a shell with the `direnv` hook, verify that `openspec` resolves to the locked executable in the repo and its subdirectories and that leaving restores the original PATH.
