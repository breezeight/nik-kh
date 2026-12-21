# Proposal

## Why

The spec-driven development (SDD) overview and its four companion pages live in two directories, and the AI index lists the companion pages separately. A single section gives readers a clear starting point and a path from general SDD concepts to the repository's OpenSpec workflow.

## What Changes

- Consolidate the existing overview and four companion pages under `docs/dev/ai/spec-driven-development/`, preserving the current filenames and the pending edits to the SDD explanation.
- Make the overview a reference index that lists the four companion pages, with the framework-neutral explanation first. Direct readers to the OpenSpec how-to for quick-start instructions and to `DEVELOPMENT.md` for repository policy.
- Add a Spec-Driven Development section under AI & Tools in the site navigation and replace the AI index's four SDD entries with one link to the new section.
- Update repository links and navigation entries that point to the old locations.
- **BREAKING** The published page paths change. Redirects for saved external links, broader content rewrites, and changes to OpenSpec tooling, configuration, or deployment are outside this change.

## Capabilities

### New Capabilities

- **sdd-documentation** makes the general SDD explanation and the repository's OpenSpec guides discoverable through one documentation section.

### Modified Capabilities

## Impact

The move affects five Markdown pages, the AI index, site navigation in `mkdocs.yml`, and incoming links in `README.md`, `AGENTS.md`, and `DEVELOPMENT.md`. The broader AI-assisted development comparison remains in the parent AI section.

The change uses portable relative Markdown links, preserves each page's Diátaxis type, and requires a passing `just check-strict` build before commit.
