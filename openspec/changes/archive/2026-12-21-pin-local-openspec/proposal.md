## Why

OpenSpec currently depends on the CLI each developer has available. A checked-in npm pin and lockfile will give fresh checkouts the same CLI version.

## What Changes

- Pin OpenSpec 2.4.1 as an exact development dependency in a private npm manifest and commit the npm lockfile.
- Extend `just install` to install Zensical and the locked OpenSpec CLI and enable Git hooks. Document the prerequisites for the combined setup.
- Add an optional `direnv` configuration so contributors can run `openspec` directly inside this checkout.

## Capabilities

### New Capabilities

### Modified Capabilities

- `agent-setup` gains a reproducible repository-local CLI setup for OpenSpec contributors.

## Impact

The change affects the root npm manifest and lockfile, `justfile.zensical`, `.envrc`, and `DEVELOPMENT.md`. It follows the constitution's reproducibility and tooling review principles by locking the single new development dependency and extending the existing setup recipe. The site build, deployment, global CLI installation, and generated agent skill migration are outside scope.
