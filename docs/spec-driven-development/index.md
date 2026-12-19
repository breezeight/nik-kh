---
title: Spec-Driven Development
abstract: Learn about spec-driven development, how OpenSpec implements it, and how to use it in this repository
render_macros: false
---

Spec-driven development (SSD) is a workflow for making decisions about tooling, CI/CD, deployment, and architecture changes. Rather than coding first and documenting later, you write a specification first—what the change is, why it matters, and how you'll know it worked. Only then do you build it.

This repository uses **OpenSpec**, an open-source tool that makes SSD practical and collaborative.

## What's here

| Page | Purpose |
|---|---|
| [What is Spec-Driven Development?](../dev/ai/spec-driven-development-explanation.md) | The why, when, and benefits of SSD |
| [OpenSpec How-To](../dev/ai/openspec-howto.md) | Practical guide: commands, workflow, examples |
| [OpenSpec Concepts](../dev/ai/openspec-explanation.md) | Architecture: specs, changes, deltas, archive, schemas |
| [OpenSpec Command Reference](../dev/ai/openspec-command-reference.md) | Quick lookup for all commands |

## When to use OpenSpec

Write a spec for changes to:
- Tooling (build, linting, testing)
- CI/CD and deployment
- Site structure or configuration
- Architecture or major refactors

**Don't** write a spec for:
- Editing or writing content pages (follow CONTENT.md instead)
- Bug fixes in existing code
- Small documentation updates

## Quick start

```bash
# Start a new change with AI assistance (Claude Code or Cursor)
/opsx:propose "add GitHub Actions workflow for security scanning"

# Or create one manually
openspec new change add-security-scanning

# View current state
openspec list

# When done implementing
openspec archive add-security-scanning
```

For detailed steps, see [OpenSpec How-To](../dev/ai/openspec-howto.md).

## See also

- **CONSTITUTION.md** — Non-negotiable project principles (at repo root)
- **AGENTS.md** — Agent setup and MCP servers (at repo root)
- **DEVELOPMENT.md** — Tools, build, deployment (at repo root)
- **CONTENT.md** — Content rules and guidelines (at repo root)
