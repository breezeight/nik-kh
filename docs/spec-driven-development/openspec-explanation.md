---
title: 'OpenSpec: Concepts and Architecture'
abstract: Understand how OpenSpec organizes specs, changes, and archives; how it differs from other tools
---

## What is OpenSpec?

OpenSpec is a workflow tool for spec-driven development. It helps you:

- Write and organize specifications
- Propose changes to those specifications
- Implement changes
- Archive decisions for future reference

The key insight: **specs are versioned Markdown files in Git**, not entries in a database. This means:
- Specs are readable in any editor
- Changes are trackable in Git history
- Archives are immutable records
- No external service required

## Directory Structure

```
openspec/
├── specs/                    # Source of truth: current behavior
│   ├── agent-setup/
│   │   └── spec.md
│   ├── content-skill/
│   │   └── spec.md
│   └── learning-task-skill/
│       └── spec.md
│
├── changes/                  # Proposed changes (work in progress)
│   ├── add-security-scanning/
│   │   ├── proposal.md       # Intent and scope
│   │   ├── design.md         # Technical approach
│   │   ├── specs/            # Delta specs (what changes)
│   │   │   └── ci/
│   │   │       └── spec.md
│   │   └── tasks.md          # Implementation checklist
│   │
│   └── archive/              # Finished changes (immutable)
│       └── 2026-12-19-add-security-scanning/
│           ├── proposal.md
│           ├── design.md
│           ├── specs/
│           └── tasks.md
│
└── config.yaml              # Project configuration
```

### Specs (Source of Truth)

`openspec/specs/` contains specifications for each domain or feature:

- **agent-setup/spec.md** — Agent configuration, MCP servers, skills
- **content-skill/spec.md** — Content standards and skill system
- **learning-task-skill/spec.md** — ClickUp learning task creation

Each spec describes **current behavior and requirements** for that domain.

### Changes (Work in Progress)

`openspec/changes/` contains proposed modifications:

**Artifacts in a change:**

- **proposal.md** — What are you building? Why? What's out of scope?
- **design.md** — How will it work? What tradeoffs did you consider?
- **specs/** — Delta specs (only the parts that change)
- **tasks.md** — Checklist of implementation steps

**All artifacts are editable.** If the design changes mid-implementation, update `design.md`.

### Archive (History)

`openspec/changes/archive/` preserves completed changes:

- Format: `YYYY-MM-DD-change-name/`
- Includes full history (proposal, design, tasks)
- Read-only; changes are recorded, not undone
- Useful for understanding past decisions

**Key benefit:** Future maintainers can read why a decision was made, not just what was decided.

## Delta Specs

**Delta = only describe what changes.**

When you create a change that modifies a spec, you don't rewrite the entire spec. Instead:

1. Create `changes/<change-name>/specs/` with only the **changed sections**
2. Mark them as ADDED, MODIFIED, or REMOVED
3. When you archive, these deltas **merge into** `openspec/specs/`

**Example:**

Original spec:
```markdown
## Requirements
- R1: System must support 100 users
- R2: Response time < 100ms
```

Your change only affects R1:
```markdown
## Requirements
- R1: (MODIFIED) System must support 1000 users (10x increase)
```

When archived, the main spec becomes:
```markdown
## Requirements
- R1: System must support 1000 users
- R2: Response time < 100ms
```

**Why deltas?** They scale to large codebases. You're not copying entire specs, just describing what changes.

## Configuration: config.yaml

**Purpose:** Inject project context into every generated artifact, define rules and guidance.

**What goes in config.yaml:**

- **schema** — Which workflow template to use (default: `spec-driven`)
- **context** — Project principles, tech stack, conventions
- **rules** — Custom rules for specific artifact types
- **operations** — Guidance for `apply` and `archive`

**Example:**

```yaml
schema: spec-driven

context: |
  Non-negotiable principles (see CONSTITUTION.md):
  - Portable plain-Markdown content
  - Strict build always green
  ...

rules:
  proposal:
    - State what's out of scope
  tasks:
    - Each task should fit in 1–3 hours
```

When you run `/opsx:propose`, the AI reads this config and applies the rules.

## Schemas

**Schema** = template for the workflow. It defines:

- Which artifacts to create (proposal, design, specs, tasks)
- Dependencies between artifacts (e.g., can't apply before design is done)
- Instructions for the AI on each artifact
- Output file locations

**Default schema:** `spec-driven` — suitable for most projects.

**Custom schemas:** You can fork or create new ones in `openspec/schemas/`.

## Workflow: Propose → Apply → Archive

```
+----------+
| Propose  |  AI or CLI creates all artifacts
+----+-----+
     |
     v
+----------+
| Review   |  You review and iterate
|          |  Edit any artifact
+----+-----+
     |
     v
+----------+
| Apply    |  Implement the changes
|          |  Tasks are checked off
+----+-----+
     |
     v
+----------+
| Archive  |  Merge specs, preserve history
+----------+
```

**Key principle:** Every step is editable. Documents don't lock down; they evolve.

## Integrations: 39+ Tools

OpenSpec generates **skills** (instructions) for:
- Claude Code, Cursor, Codex
- GitHub Copilot, Amazon Q, Devin, Windsurf
- 33 more AI tools

Each tool gets skills in its native format:
- Claude Code: `.claude/skills/opsx-propose/SKILL.md`
- Cursor: `.cursor/skills/opsx-propose/SKILL.md`
- GitHub Copilot: `.github/skills/opsx-propose/SKILL.md`

Skills are **generated by `openspec init`** and **regenerated by `openspec update`**. Custom skills you add are left alone.

## State from Filesystem

**How does OpenSpec know the status of a change?**

It reads the filesystem:

- If `openspec/changes/<name>/` exists → change is in progress
- If all tasks in `tasks.md` are checked → change is ready to archive
- If `openspec/changes/archive/<name>/` exists → change is finished

No database, no config file tracking status. The filesystem is the source of truth.

**Benefit:** You can manually edit artifacts and OpenSpec stays in sync. You don't need UI or build tools to manage state.

## OpenSpec vs. Spec Kit

Spec Kit (the predecessor) was more rigid:

| Aspect | Spec Kit | OpenSpec |
|---|---|---|
| Customization | Built-in or code-based | YAML config + editable schemas |
| Workflow | Sequential phases (locked) | Dependency graph (iterate anytime) |
| Delta specs | Not emphasized | Central design; only describe changes |
| Tool support | Specific to one/few tools | 39+ tools with uniform interface |
| State tracking | Config or manifest | Filesystem (specs/ vs changes/) |

**OpenSpec philosophy:** "Agree first, then build confidently—with flexibility."

## Real Example: This Repository

This project's specs are in `openspec/specs/`:

- **agent-setup/** — How agents are configured
- **content-skill/** — Content standards and skill system
- **learning-task-skill/** — ClickUp task creation

If you want to modify agent configuration:

```bash
/opsx:propose
# "Add GitHub Copilot to the list of supported agents"
```

OpenSpec will:
1. Create a change in `openspec/changes/add-github-copilot/`
2. Draft a proposal, design, and **delta spec** for `agent-setup/`
3. Create tasks for implementation
4. When you archive, the delta merges into `openspec/specs/agent-setup/spec.md`

## See Also

- [OpenSpec How-To](openspec-howto.md) — Step-by-step workflow
- [What is Spec-Driven Development?](../dev/ai/spec-driven-development-explanation.md) — Why specs matter
- [OpenSpec Command Reference](openspec-command-reference.md) — All commands
- **CONSTITUTION.md** — Non-negotiable principles (at repo root)
- [Official OpenSpec Docs](https://github.com/Fission-AI/OpenSpec)
