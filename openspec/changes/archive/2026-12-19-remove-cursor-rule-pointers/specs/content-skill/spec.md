# Content Standards Delta

## ADDED Requirements

### Requirement: Shared guideline discovery in Cursor

Cursor sessions SHALL use the repository's `AGENTS.md` and `CONTENT.md` to identify applicable guidelines. The repository SHALL keep the guideline text in `guidelines/` and omit Cursor-specific guideline pointers.

#### Scenario: Finding rules for a documentation edit

- **WHEN** a fresh Cursor session is asked to edit a page in the repository
- **THEN** it uses the applicability information in `CONTENT.md` to read the relevant guidelines without an explicit prompt to locate them

#### Scenario: Adding a guideline

- **WHEN** a maintainer adds a guideline under `guidelines/` and indexes it in `CONTENT.md`
- **THEN** Cursor can discover it through the same shared instructions
