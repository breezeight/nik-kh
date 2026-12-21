## ADDED Requirements

### Requirement: Reproducible OpenSpec CLI setup

The repository MUST declare an exact OpenSpec CLI version. The documented `just install` command MUST install Zensical and the locked OpenSpec CLI into the checkout and enable the repository's Git hooks.

#### Scenario: Setting up development tools from a fresh clone

- **GIVEN** a fresh checkout and the documented development prerequisites
- **WHEN** a contributor runs `just install`
- **THEN** the checkout's OpenSpec executable reports the version declared by the repository
- **AND** Zensical is available via `uv run zensical` and Git uses the repository's `.githooks` directory
- **AND** the dependency lockfile is unchanged

#### Scenario: Using OpenSpec with a repository-local PATH

- **GIVEN** the dependencies are installed and `direnv` is enabled and authorized for this checkout
- **WHEN** a contributor enters the repo or one of its subdirectories
- **THEN** a bare `openspec` command resolves to the checkout's locked executable
- **AND** leaving the repo restores the shell's previous PATH
