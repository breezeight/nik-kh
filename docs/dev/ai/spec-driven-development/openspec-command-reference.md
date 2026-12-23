---
title: 'OpenSpec Command Reference'
abstract: Quick lookup for OpenSpec CLI commands and workflow skills
---

## Setup

| Command | Purpose |
|---|---|
| `openspec init [path]` | Initialize OpenSpec in this repo; optionally specify tools (`--tools claude,cursor`) |
| `openspec update [path]` | Regenerate AI skills after OpenSpec upgrade |
| `openspec doctor` | Health check; find configuration issues |
| `openspec context [path]` | Show assembled project context |

## Viewing State

| Command | Purpose |
|---|---|
| `openspec list` | List all changes (current and archived) |
| `openspec list --specs` | List only specs |
| `openspec list --change` | List only current changes (not archived) |
| `openspec list --sort name` | Sort by name (default: by date) |
| `openspec show <name>` | Display a specific change or spec |
| `openspec view` | Interactive dashboard (curses UI) |
| `openspec status --change <id>` | Show task completion status for a change |

## Managing Changes

| Command | Purpose |
|---|---|
| `openspec new change <name>` | Create empty change folder |
| `openspec instructions --change <id>` | Show next steps (what to do now) |
| `openspec instructions <artifact>` | Show instructions for a specific artifact |
| `openspec archive <name>` | Merge delta specs, move change to archive |
| `openspec validate [item]` | Check change or spec structure for errors |
| `openspec validate --all --json` | Validate all items; output JSON for CI |

## Configuration

| Command | Purpose |
|---|---|
| `openspec config list` | Show all configuration values |
| `openspec config get <key>` | Get a specific config value |
| `openspec config set <key> <value>` | Set a configuration value |
| `openspec config unset <key>` | Remove a configuration value |
| `openspec config reset` | Reset to defaults |
| `openspec config edit` | Open config in `$EDITOR` |
| `openspec config profile` | Show/change which workflows are available |

## Schemas (Advanced)

| Command | Purpose |
|---|---|
| `openspec schemas` | List available schemas |
| `openspec schema init <name>` | Create a new custom schema |
| `openspec schema fork <source> [name]` | Copy and customize an existing schema |
| `openspec schema validate <name>` | Check if a schema is valid |
| `openspec schema which [name]` | Show where a schema resolves from |

## Stores (Beta)

| Command | Purpose |
|---|---|
| `openspec store setup <id> --path <path>` | Create and register a new store |
| `openspec store register <path> --id <id>` | Register an existing store |
| `openspec store list` | List all registered stores |
| `openspec store doctor [id]` | Diagnose store issues |

## AI Skills

The repository's OpenSpec skills live in `.agents/skills/`. Codex and Cursor read them directly. Claude Code uses relative links in `.claude/skills/`.

| Skill | Purpose |
|---|---|
| `openspec` | Find the skill for the task |
| `openspec-explore` | Think through an idea before proposing a change |
| `openspec-propose` | Draft the planning artifacts |
| `openspec-apply-change` | Implement the change and check off tasks |
| `openspec-update-change` | Revise a change's planning artifacts |
| `openspec-sync-specs` | Merge delta specs while keeping the change open |
| `openspec-archive-change` | Merge delta specs and archive the change |

| Agent | Example invocation |
|---|---|
| Claude Code or Cursor | `/openspec-propose Add logging to API endpoints` |
| Codex | `$openspec-propose Add logging to API endpoints` |

You can also ask for the action in plain language. See [OpenSpec's supported tools](https://openspec.dev/docs/supported-tools) for other agents.

## Common Workflows

### Create and Implement a Change

In your agent chat, use `openspec-propose` with “Add logging to API endpoints.” Review the artifacts, then use `openspec-apply-change`. After checks pass, use `openspec-archive-change`.

For a manual workflow, create the change in your terminal, edit the planning artifacts, then implement the change using `tasks.md` as a checklist. Archive it from the terminal once checks pass.

```bash
openspec new change add-api-logging
# Edit proposal.md, design.md, specs/, tasks.md manually
# Implement using tasks.md as checklist
openspec archive add-api-logging
```

### View Progress

```bash
# See all changes and specs
openspec list

# View details of a change
openspec show add-api-logging

# Check task status
openspec status --change add-api-logging
```

### Configuration

```bash
# View project context
openspec config get context

# Update a rule
openspec config set rules.proposal "- Keep proposals under 500 words"

# Regenerate skills (after changing tools in config)
openspec config set tools "claude,cursor,github-copilot"
openspec update
```

## Flags and Options

| Flag | Usage |
|---|---|
| `--help` | Show help for any command |
| `--version` | Show OpenSpec version |
| `--json` | Output as JSON (for scripting/CI) |
| `--schema <name>` | Specify a schema for a command |
| `--all` | Apply command to all items |
| `--sort <field>` | Sort results by field (name, date) |
| `--verbose` | Verbose output |
| `--quiet` | Minimal output |

## Environment Variables

| Variable | Purpose |
|---|---|
| `OPENSPEC_TELEMETRY=0` | Disable anonymous usage stats |
| `OPENSPEC_EDITOR` | Override `$EDITOR` for config editing |

## Tips

**Get help on any command:**
```bash
openspec <command> --help
```

**See available workflows (after init):**
```bash
openspec config profile
# Shows which of the ~10 available workflows are enabled
```

**Regenerate skills after tool upgrade:**
```bash
openspec update
```

**Check everything before archiving:**
```bash
openspec validate <change-name>
just check-strict              # For documentation changes
npm test                       # For code changes
```

**Find and view an old decision:**
```bash
openspec list --specs          # Find the spec name
openspec show <spec-name>      # Read current version
# To see decision process:
ls openspec/changes/archive/   # Find archived change
# Read openspec/changes/archive/*-<change-name>/proposal.md
```

## See Also

- [OpenSpec How-To](openspec-howto.md) — Practical workflow guide
- [OpenSpec Concepts](openspec-explanation.md) — Architecture and design
- [Official OpenSpec Docs](https://github.com/Fission-AI/OpenSpec) — Complete reference
