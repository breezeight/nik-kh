---
title: 'How-To: OpenSpec Workflow'
abstract: Step-by-step guide to creating, refining, implementing, and archiving changes with OpenSpec
---

## Setup (One-Time)

From the repository root, install the locked OpenSpec CLI.

```bash
just install
```

The checkout includes skills in `.agents/skills/`, with relative links in `.claude/skills/` for Claude Code. Cursor and Codex read the shared skills directly. If `openspec` is outside your shell's `PATH`, run the terminal commands below with `npm exec -- openspec`.

## Workflow: Propose → Apply → Archive

### Step 1: Propose a Change

**Using an agent**

Send the proposal request in your agent chat.

- **Claude Code or Cursor** `/openspec-propose Add GitHub Actions security scanning`
- **Codex** `$openspec-propose Add GitHub Actions security scanning`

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

**Using an agent**

Use the `openspec-apply-change` skill in your agent chat.

The agent will:
1. Work through each task
2. Create files, write code, update configuration
3. Check off tasks as done
4. Report what was implemented

**During implementation:**
- If the design changes, update `design.md`
- Use `openspec-update-change` to revise planning artifacts during implementation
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

If the design or requirements changed during implementation, use `openspec-update-change` to revise the planning artifacts.

### Step 5: Archive the Change

When implementation is complete, all tasks are checked off, and tests pass, use the `openspec-archive-change` skill in your agent chat. To archive from the terminal, run the following command.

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

1. Use `openspec-propose` with “Add a `just lint-python` recipe for linting Python code.”
2. Review the proposal, design, and specs, then use `openspec-apply-change`.
3. Check that `just lint-python --help` works, then use `openspec-archive-change`.

### Example 2: Complex Deployment Change

You want to change CI/CD strategy.

1. Use `openspec-propose` with “Migrate GitHub Actions from `setup-python` to `uv` to reduce CI time.”
2. Review the design for the expected speedup, the specs for Python version and platform coverage, and the tasks for local and CI checks.
3. Use `openspec-apply-change`. If the design changes, use `openspec-update-change` to revise the plan.
4. Once tasks are complete and CI passes, use `openspec-archive-change`.

### Example 3: Incremental Development

1. Use `openspec-explore` with “What if we split the site generator workflow into separate steps?”
2. When you're ready, use `openspec-propose` with “Split the Zensical workflow into check, build, and deploy steps.”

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

Use `openspec-update-change` to revise the design, then continue implementation. If you want to abandon the change:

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
