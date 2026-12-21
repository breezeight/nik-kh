## Context

The repository manages Python tooling with `uv` and exposes setup through `just`. There is no npm manifest yet. OpenSpec 2.4.1 ships on npm and requires Node.js 22.20.0 or later.

## Goals / Non-Goals

Provide one setup command for contributors on a fresh checkout with the documented prerequisites. Installation of Node.js and generation of agent skills are outside the setup command's scope.

## Decisions

- Use a private root `package.json` with `@fission-ai/openspec` pinned to `2.4.1` and generate `package-lock.json` with npm. This locks the package and its transitive dependencies. A pinned standalone download would require platform-aware bootstrap logic.
- Extend `just install` so it runs `uv sync`, `npm ci --include=dev`, and then the existing Git hook setup. The combined command uses the npm lockfile on every install, including when npm is configured to omit development dependencies by default.
- Show `./node_modules/.bin/openspec --version` in `DEVELOPMENT.md` so the verification command always targets the checkout's executable.
- A root `.envrc` uses `PATH_add node_modules/.bin` so an enabled `direnv` hook selects the checkout's OpenSpec while the user is in the repo. Each contributor authorizes the environment with `direnv allow`. Setup and `npm exec` also work in shells without the hook.

## Risks / Trade-offs

- The combined setup requires a supported Node.js version and the existing Python dependency checkout. Document those prerequisites and declare the Node.js minimum in the npm manifest.
- Local packages in `node_modules/` are disposable. npm recreates the directory from the lockfile during installation.
