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

## Agent Integrations

For a project install, OpenSpec keeps one copy of each skill under `.agents/skills/`. For example,  
Codex and Cursor read `.agents/skills/openspec-propose/SKILL.md` directly. Claude Code reaches the  
same file through the relative link at `.claude/skills/openspec-propose`. [OpenSpec supported tools](https://openspec.dev/docs/supported-tools)

`openspec init --scope project` installs these skills, and `openspec update` refreshes the built-in skills.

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
│   │   ├── proposal.md       
│   │   ├── design.md         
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

A **capability** is an area of system behavior that groups related requirements. It has a stable
name across changes. Its main spec at `openspec/specs/<capability>/spec.md` describes the behavior
the system is currently expected to provide. [OpenSpec glossary.](https://openspec.dev/docs/glossary)  For example:

- **agent-setup/spec.md** — Agent configuration, MCP servers, skills
- **content-skill/spec.md** — Content standards and skill system
- **learning-task-skill/spec.md** — ClickUp learning task creation

For example, `agent-setup` groups separate requirements for documenting ClickUp and Linear MCP
configuration. If the expected ClickUp setup changes, a delta spec can update that requirement
within the same capability.

### Changes (Work in Progress)

`openspec/changes/` contains proposed modifications:

**Artifacts in a change:**

- **proposal.md** — why, and what changes (includes a list of new or modified capabilities)
- **design.md** — technical decisions (only when the change needs one)
- **specs/** — what "done" means, as testable requirements. Delta specs (only the parts that change)
- **tasks.md** — Checklist of implementation steps

**All artifacts are editable.** If the design changes mid-implementation, update `design.md`.

### Archive (History)

`openspec/changes/archive/` preserves completed changes:

- Format: `YYYY-MM-DD-change-name/`
- Includes full history (proposal, design, tasks)
- Read-only; changes are recorded, not undone
- Useful for understanding past decisions

**Key benefit:** Future maintainers can read why a decision was made, not just what was decided.

## State from Filesystem

OpenSpec reads change state from the files in the selected OpenSpec root.

- Active changes have their own folders under `openspec/changes/`.
- In the default `spec-driven` schema, checkboxes in `tasks.md` record implementation progress.
- Archived changes live under `openspec/changes/archive/YYYY-MM-DD-<name>/`.

A **store (beta)** is a separate Git repository that keeps the same `openspec/specs/` and
`openspec/changes/` layout. Its `.openspec-store/store.yaml` identifies the store, and the local
registry maps its name to a checkout. A store-only project selects the store with `store:` in
its `openspec/config.yaml`. OpenSpec reads change state from the files in that checkout.
[OpenSpec stores guide](https://openspec.dev/docs/stores)

OpenSpec 2.4 added dedicated store checkouts, so each worktree or clone can keep its own copy of
the planning files. [OpenSpec 2.4 release notes](https://github.com/Fission-AI/OpenSpec/releases/tag/v2.4.0)

## Quickstart: OpenSpec Workflows

This example follows `raise-session-limit`, a change that raises the required concurrent session
capacity from 100 to 1,000 in the `user-sessions` capability. Each OpenSpec workflow has a skill
that tells your agent how to carry it out. Ask for the action in plain language or invoke the skill
by name in your agent chat. The examples use Claude Code's `/` prefix. Codex uses `$`, as in
`$openspec-apply-change`.
[OpenSpec Quickstart](https://openspec.dev/docs/quickstart#the-loop-at-a-glance)

```
+--------------------------+
| Explore (optional)       |  Clarify the intended behavior
| /openspec-explore        |
+--------------------------+
             |
             v
+--------------------------+
| Propose                  |  Draft the planning artifacts
| /openspec-propose        |
+--------------------------+
             |
             v
+--------------------------+
| Review (human)           |  Review and revise the planning artifacts
+--------------------------+
             |
             v
+--------------------------+
| Apply                    |  Implement the change and check off tasks
| /openspec-apply-change   |
+--------------------------+
             |
             v
+--------------------------+
| Archive                  |  Merge specs and preserve the change history
| /openspec-archive-change |
+--------------------------+
```

### 1. Explore the idea

Use `/openspec-explore` and ask what would need to change to support 1,000 concurrent sessions.
Together, check what the existing `user-sessions` capability promises and decide how to measure
success. If the intended behavior is already clear, start with Propose.

### 2. Propose the change

The `user-sessions` capability already has a main spec that requires support for 100 concurrent
sessions. Use `/openspec-propose` with the request “Create a change named `raise-session-limit`
to support 1,000 concurrent sessions.” The agent drafts the change under `openspec/changes/`.

```text
openspec/
├── specs/
│   └── user-sessions/
│       └── spec.md             # Existing main spec
└── changes/
    └── raise-session-limit/
        ├── proposal.md
        ├── specs/
        │   └── user-sessions/
        │       └── spec.md     # Proposed delta for the same capability
        ├── design.md           # Included when technical decisions need documenting
        └── tasks.md
```

The proposal lists `user-sessions` under **Modified Capabilities**. The existing main spec keeps
its current requirement until the delta is synced. See [Delta Specs](#delta-specs).

### 3. Review the plan

Review the artifacts yourself. Check that the proposal covers the intended scope, the capability's
delta spec makes the new capacity testable with a scenario, and the tasks cover that requirement.
Review any design decisions too. To delegate edits, use `/openspec-update-change raise-session-limit`
and describe what to revise.

### 4. Apply the plan

Use `/openspec-apply-change raise-session-limit`. The agent reads the plan, implements the tasks, and
checks them off in `tasks.md`. If implementation reveals a gap in the plan, revise the affected
artifacts and run the skill again. The checklist records where to resume.

### 5. Archive the completed change

Once the tasks are complete and the checks pass, use `/openspec-archive-change raise-session-limit`.
In the usual archive flow, the delta updates the main spec for the capability at
`openspec/specs/user-sessions/spec.md`, and the change folder moves to `openspec/changes/archive/`.
When a change introduces a new capability, its delta creates a new main spec.
[OpenSpec archive walkthrough](https://openspec.dev/docs/quickstart#step-5-archive)

## Delta Specs

A delta spec describes the requirements a change adds, modifies, removes, or renames. It lives in
`openspec/changes/<change>/specs/<capability>/spec.md` and corresponds to the main spec at
`openspec/specs/<capability>/spec.md`. [OpenSpec delta spec reference](https://openspec.dev/docs/schemas/spec-driven#delta-specs-specmd)

Suppose the main spec for `user-sessions` requires 100 concurrent sessions. A change to raise the
limit to 1,000 keeps the requirement and scenario names and includes the full updated requirement
block.

```markdown
# Spec Delta

## MODIFIED Requirements

### Requirement: Concurrent user sessions
The service MUST support at least 1,000 concurrent authenticated sessions.

#### Scenario: Reaching the supported session count
- **WHEN** another user signs in with valid credentials while 999 sessions are active
- **THEN** the service creates the new session and keeps the existing sessions active
```

When archive syncs the delta, OpenSpec replaces the matching requirement in the main spec and
retains the other requirements. The archived change keeps the delta as a record of what changed.
[OpenSpec archive walkthrough](https://openspec.dev/docs/quickstart#step-5-archive)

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

When you use `openspec-propose`, the agent reads this config and applies the rules.

## Schemas

**Schema** = template for the workflow. It defines:

- Which artifacts to create (proposal, design, specs, tasks)
- Dependencies between artifacts (e.g., can't apply before design is done)
- Instructions for the AI on each artifact
- Output file locations

**Default schema:** `spec-driven` — suitable for most projects.

**Custom schemas:** You can fork or create new ones in `openspec/schemas/`.

## Real Example: This Repository

This project's specs are in `openspec/specs/`:

- **agent-setup/** — How agents are configured
- **content-skill/** — Content standards and skill system
- **learning-task-skill/** — ClickUp task creation

To propose a change to the agent configuration, you could ask `openspec-propose` to add GitHub Copilot to the list of supported agents.

OpenSpec will:
1. Create a change in `openspec/changes/add-github-copilot/`
2. Draft a proposal, design, and **delta spec** for `agent-setup/`
3. Create tasks for implementation
4. When you archive, the delta merges into `openspec/specs/agent-setup/spec.md`

## See Also

- [OpenSpec How-To](openspec-howto.md) — Step-by-step workflow
- [What is Spec-Driven Development?](spec-driven-development-explanation.md) — Why specs matter
- [OpenSpec Command Reference](openspec-command-reference.md) — All commands
- **CONSTITUTION.md** — Non-negotiable principles (at repo root)
- [Official OpenSpec Docs](https://github.com/Fission-AI/OpenSpec)
