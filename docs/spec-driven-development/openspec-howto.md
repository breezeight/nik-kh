---
title: 'How-To: OpenSpec Workflow'
abstract: Step-by-step guide to creating, refining, implementing, and archiving changes with OpenSpec
---

## Setup (One-Time)

If you haven't set up OpenSpec on this machine:

```bash
cd /path/to/this/repo
openspec init --tools claude,cursor
# or add more tools: --tools claude,cursor,github-copilot
```

This creates:
- `openspec/specs/` — existing behavior
- `openspec/changes/` — your changes
- `openspec/config.yaml` — project configuration
- `.claude/skills/opsx-*` — Claude Code skills
- Equivalent skills for Cursor and other tools

## Workflow: Propose → Apply → Archive

### Step 1: Propose a Change

**Using AI (Claude Code or Cursor):**

In any agent, type a skill command:

```
/opsx:propose
```

The agent will ask you to describe what you want to build. For example:

> "Add GitHub Actions workflow for running security scans on every push to main"

The agent will draft:
- **proposal.md** — Intent, scope, approach
- **design.md** — Technical decisions
- **specs/`<domain>`/spec.md** — Structured requirements
- **tasks.md** — Implementation checklist
- **.openspec.yaml** — Change metadata (optional)

**Using the CLI:**

```bash
openspec new change add-security-scanning
```

This creates an empty change folder. You'll write artifacts manually.

### Step 2: Review Artifacts

The agent creates all artifacts in `openspec/changes/add-security-scanning/`. Review each:

- **proposal.md** — Does this capture what you want? Adjust if not.
- **design.md** — Are the technical choices sound? Change if needed.
- **specs/** — Are requirements testable? Add or remove scenarios.
- **tasks.md** — Is the breakdown clear? Can someone implement this?

**Everything is editable.** Change anything that's not right; don't proceed with unclear artifacts.

### Step 3: Implement (Apply)

When you're satisfied with the plan:

**Using AI (Claude Code or Cursor):**

```
/opsx:apply
```

The agent will:
1. Work through each task
2. Create files, write code, update configuration
3. Check off tasks as done
4. Report what was implemented

**During implementation:**
- If the design changes, update `design.md`
- Use `/opsx:update` to revise any artifact mid-implementation
- The spec can iterate; it's not locked

**Manually:**

```bash
openspec instructions --change add-security-scanning
# Returns JSON with next steps

# or view in CLI
openspec show add-security-scanning
```

This shows what's next. Work through tasks and update `tasks.md` as you go.

### Step 4: Verify Everything Worked

**Run checks:**

```bash
# For documentation changes
just check-strict

# For code changes
npm test          # or your test command
npm run lint      # or your linter

# View the change's status
openspec status --change add-security-scanning
```

**Ensure:**
- No broken links or build warnings
- Tests pass
- Code follows project conventions

**Update the spec if you found issues:**

```
/opsx:update
```

Revise design or specs to reflect what you actually built.

### Step 5: Archive the Change

When implementation is complete, all tasks checked, and tests pass:

```bash
openspec archive add-security-scanning
```

This:
1. Merges delta specs from `changes/add-security-scanning/specs/` into `openspec/specs/`
2. Moves the change to `openspec/changes/archive/2026-12-19-add-security-scanning/`
3. Preserves full history (proposal, design, tasks) for future reference

**Git:** Commit and push:

```bash
git add openspec/
git commit -m "build: add GitHub Actions security scanning

- Workflow runs on every push to main
- Scans for vulnerabilities using semgrep
- Fails build if critical issues found

Via OpenSpec change: add-security-scanning"

git push
```

## Examples

### Example 1: Small Tooling Change

You want to add a new `just` recipe for a common task.

```bash
# Propose
/opsx:propose
# > "Add 'just lint-python' recipe for linting Python code"

# Review the proposal, design, and specs
# Adjust if needed

# Apply
/opsx:apply

# Check it works
just lint-python --help

# Archive
openspec archive add-lint-recipe
```

### Example 2: Complex Deployment Change

You want to change CI/CD strategy.

```bash
# Propose - describe the goal
/opsx:propose
# > "Migrate GitHub Actions from setup-python to uv, reducing CI time"

# Review artifacts carefully
# - Design: explain why uv is faster, what changes
# - Specs: include edge cases (Python 3.9 vs 3.12, Windows CI, etc.)
# - Tasks: break into smaller pieces (update workflow file, test locally, verify CI)

# Apply iteratively
/opsx:apply

# If design changes, update
/opsx:update

# After tasks are done and CI is green
# Archive
openspec archive migrate-ci-to-uv
```

### Example 3: Incremental Development

You're not sure yet, or the work is complex:

```bash
# Explore (think it through)
/opsx:explore
# > "What if we split the site generator workflow into separate steps?"
# Agent helps you think through the idea

# Then propose when you're ready
/opsx:propose
# > "Split Zensical build into check, build, deploy steps"
```

## Viewing and Finding Changes

```bash
# List all current and archived changes
openspec list

# View a specific change
openspec show add-security-scanning

# View only specs
openspec list --specs

# View only current changes (not archived)
openspec list --change

# Interactive dashboard
openspec view
```

## Troubleshooting

**"Which MCP servers do I need?"**

See AGENTS.md (at repo root). If a skill needs ClickUp or Linear and it's not connected, it will tell you.

**"Can I edit a change after archiving?"**

No, archived changes are read-only history. If you need to change something after archiving, create a new change.

**"I changed my mind mid-implementation. What do I do?"**

Update the design artifact with `/opsx:update`, then continue implementation. If you want to abandon the change:

```bash
# Just delete the folder (not archived yet)
rm -rf openspec/changes/add-security-scanning
```

**"How do I know if a task is complete?"**

Check the `tasks.md` file. Completed tasks are marked with checkmarks (`- [x]`).

**"Can multiple people work on the same change?"**

Not simultaneously (filesystem conflicts). Consider:
- Working on different changes
- One person implements, others review in PR
- Use git branches if you need to collaborate

## See Also

- [OpenSpec Concepts](openspec-explanation.md) — Architecture and philosophy
- [OpenSpec Command Reference](openspec-command-reference.md) — Full command list
- **CONSTITUTION.md** — Non-negotiable principles (at repo root)
- **DEVELOPMENT.md** — Tools and setup (at repo root)
- **AGENTS.md** — MCP servers and skill setup (at repo root)
