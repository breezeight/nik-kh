# Specification: Content Standards and Skill System

**Created**: 2026-12-19  
**Status**: Active

## Overview

Every page in `docs/` follows one Diátaxis type (tutorial, how-to, reference, explanation). Content rules are stored in `guidelines/` and indexed in `CONTENT.md`. All agents (Claude Code, Codex, Cursor) access the same content standards from one source of truth.

## Scenarios

### Scenario 1: Writing a New Page

A developer asks Claude Code, Codex, or Cursor to write or edit a documentation page:
1. The agent reads agent instructions → directed to `CONTENT.md` and `guidelines/`
2. Agent finds applicable rules (e.g., Diátaxis classification, linking style)
3. Agent applies rules without being told where they are

**Expected outcome**: Whether the agent is Claude Code, Codex, or Cursor, the resulting page follows the same content standards.

### Scenario 2: Moving or Renaming a Page

A developer moves a page from `docs/dev/ansible/` to `docs/dev/ansible-guides/`:
1. The move updates all links pointing to the old path
2. `CONTENT.md` and rule files do not reference the page by absolute path
3. `just check-strict` passes (no broken links)

**Expected outcome**: The move is complete in one change; strict build stays green.

### Scenario 3: Adding a Content Rule

A developer wants to add a new rule (e.g., "Use GitHub admonitions for warnings"):
1. Create the rule file in `guidelines/content/` or `guidelines/site/`
2. Add one row to `CONTENT.md`
3. For Cursor: add `.cursor/rules/<name>.mdc` with front matter + reference
4. Run `just check-strict`

**Expected outcome**: All agents can find the new rule; build passes.

## Requirements

**R1-Content Index**: `CONTENT.md` is the single index of content rules, listing every rule file exactly once with:
- Brief description
- Which files/folders it applies to
- Link to the actual rule file

**R2-Rule Files**: All content rules live in `guidelines/` as plain Markdown:
- `guidelines/content/` for page content rules (Diátaxis, general, linking, dev notes, etc.)
- `guidelines/site/` for site tooling rules (Zensical, theme, etc.)
- No rules exist only in `.cursor/rules/` or other tool-specific folders

**R3-Plain Markdown**: Rules use plain Markdown, relative links, and plain text indexes. They must be readable:
- Outside the site generator (GitHub, Obsidian, any editor)
- In fresh agent sessions without prior knowledge
- By humans reviewing pull requests

**R4-Cursor Rules**: Cursor reads rules from two sources:
- Original rule files in `guidelines/`
- Thin pointer rules in `.cursor/rules/<name>.mdc` (front matter + `@guidelines/...` reference)
- Cursor behavior and scopes remain unchanged from before the migration

**R5-Diataxis Principle**: Constitution includes Principle VI: "Every Page Has One Diátaxis Type"
- Tutorial, how-to, reference, or explanation
- Page name and tone match the type (e.g., `*-howto.md`, `*-explanation.md`, `*-index.md`)
- Mixed-type content is split into separate pages

**R6-Agent Access**: Fresh sessions of Claude Code, Codex, Cursor, and GitHub Copilot can cite content rules without being told where they are.

**R7-Strict Build**: `just check-strict` passes after every change to `docs/`, `mkdocs.yml`, `main.py`, or rule files.

## Success Criteria

- 100% of rule files are listed in `CONTENT.md`, each exactly once
- 0 rule files exist only in a tool-specific folder
- In a fresh agent session, any agent can name applicable content rules for a docs edit without being prompted
- Moving/renaming a page does not break links; strict build stays green
- Cursor applies content rules to `docs/` edits with the same scopes and triggers as before the migration
