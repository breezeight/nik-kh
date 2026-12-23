# Agent Instructions

These instructions apply to every coding agent working in this repository (Claude Code, Codex,
Cursor, GitHub Copilot, and others).

## Project guidance

Read these before changing anything:

| File | What it governs |
|---|---|
| [CONSTITUTION.md](CONSTITUTION.md) | Non-negotiable principles. Wins over everything else |
| [CONTENT.md](CONTENT.md) | Index of the content rules in [guidelines/](guidelines/). Read the rules that apply before writing or editing a page in `docs/` |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Tooling, build, checks, deployment, agent setup |
| [Spec-Driven Development](docs/dev/ai/spec-driven-development/index.md) | OpenSpec workflow for tooling, CI, and deployment changes |

**Changes to tooling, CI, deployment or site structure** go through OpenSpec
(`openspec-propose` → review → `openspec-apply-change` → `openspec-archive-change`).
For content edits, follow [CONTENT.md](CONTENT.md).

**Always run** `just check-strict` before committing changes to `docs/`, `mkdocs.yml` or `main.py`.

## Commit workflow

**Every agent must ask for review before committing:**
1. Show all changes with `git diff` or similar
2. Ask for explicit approval
3. Proceed with commit only after the user confirms

Do not commit immediately after editing files — always review and ask first.

## Skills

| Skill | Purpose | Uses |
|---|---|---|
| `clickup-learning-task` | Create or update personal learning tasks in ClickUp list "Nicola Learning" | ClickUp |
| [`openspec`](.agents/skills/openspec/SKILL.md) | Select the OpenSpec skill for the requested workflow | OpenSpec CLI |

- Source of project skills: `.agents/skills/<name>/SKILL.md` (read by Codex).
- Claude Code reads `.claude/skills/`, where project skills are symlinks to `.agents/skills/`.
- `openspec init --scope project` installs the OpenSpec skills. `openspec update` refreshes them.

## MCP servers

| Server | Endpoint | Purpose | Used by | Boundary |
|---|---|---|---|---|
| ClickUp | `https://mcp.clickup.com/mcp` | Nicola's **personal** area: learning tasks and other personal tasks | `clickup-learning-task` | Personal only. Never put Addictive work here |
| Linear | `https://mcp.linear.app/mcp` | **Addictive** company work | — | Company only. Never put personal tasks here |

The two trackers are never mixed. If a request does not say which area it belongs to, ask.
How to connect the servers: [DEVELOPMENT.md § AI Agents Setup](DEVELOPMENT.md#ai-agents-setup).

## Session completion

**When ending a work session**, complete the steps below. Work is not complete until `git push` succeeds.

**Workflow:**

1. **File follow-ups** — Note anything that needs a later pass (issues, todos, or your tracker of choice).
2. **Run quality gates** (if code or tooling changed) — Tests, linters, builds as applicable.
3. **PUSH TO REMOTE**:
   ```bash
   git pull --rebase
   git push
   git status  # should show "up to date with origin"
   ```
4. **Clean up** — Clear stashes, prune remote branches if you use that workflow.
5. **Verify** — Changes committed and pushed.
6. **Hand off** — Short context for the next session if someone else continues the work.

**Rules:**

- Do not stop before `git push` when the goal was to land work on the remote.
- If push fails, fix and retry until it succeeds or you have a deliberate reason to stop.
