# Proposal

## Why

Cursor's project rules duplicate the routing already documented in the shared content index. A single entry point reduces the work needed to add or change a guideline.

## What Changes

- Remove the ten tracked pointers under `.cursor/rules/`.
- Document how Cursor finds shared guidelines through `AGENTS.md` and `CONTENT.md`.
- **BREAKING** for Cursor rule triggers. Remove the pointer-specific automatic loading and glob behavior.

## Capabilities

### New Capabilities

### Modified Capabilities

- `content-skill` — Replace the Cursor pointer requirement with shared guideline discovery.

## Impact

The change covers Cursor pointer files, the content index, the development guide, and the content standards spec. Site content, build configuration, deployment, and agent skills fall outside its scope. The shared Markdown rules preserve portability, and the strict build checks the site before archiving.
