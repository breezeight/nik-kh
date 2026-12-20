---
title: What is Spec-Driven Development?
abstract: Why write specs, when to use them, and how they fit into collaborative development
---

## Why Specs?

In vibe coding, you give an AI coding agent a short prompt, see what it builds, and steer it with follow-up prompts. That quick feedback loop helps when you're exploring a prototype. As the work grows, each correction can displace an earlier assumption. For example, asking the agent to accept a new preference value could inadvertently change how it handles invalid values if that behavior was only discussed in passing.

Spec-driven development gives the team and the agent a shared record of what the change should achieve. Reviewing the spec before implementation gives people a chance to question assumptions about scope, expected behavior, and what counts as success. Reviewing the design and tasks exposes technical tradeoffs and makes it clear how the team will verify the result.

The spec stays useful as the work evolves. If a conversation changes a requirement, the team can record the decision in the spec and carry it into later implementation and review. Acceptance criteria give reviewers a way to check both the new behavior and earlier requirements that still apply. [Hari Krishnan, *Vibe Coding vs Spec-Driven Development*](https://intent-driven.dev/blog/2025/12/15/vibe-coding-vs-spec-driven-development/)

## What's in a Spec?

A complete spec answers:

- **What** are you building? (feature, tool, process change)
- **Why** does it matter? (business value, pain point solved)
- **How** will it work? (high-level approach, tradeoffs considered)
- **How do we know it worked?** (acceptance criteria, test scenarios)
- **What's NOT included?** (clear scope boundaries)

A spec also includes:
- **Design**: technical approach, decisions, alternatives considered
- **Tasks**: implementation checklist
- **Specs**: structured requirements (edge cases, scenarios, error handling)

## When to Use SSD

Use SSD for changes that are:

- **Expensive to undo** — Architecture, CI/CD, deployment, security
- **Cross-cutting** — Changes that affect multiple systems or teams
- **Novel** — Problems you haven't solved the same way before
- **Risky** — Decisions with long-term consequences

**Don't use SSD** for:
- Small, reversible changes (content edits, bug fixes, refactors of existing code)
- Routine maintenance
- Well-understood, repetitive work

## Benefits

**For the builder:**
- Clear target before you start
- Fewer surprises mid-implementation
- Easier to explain what you built and why

**For reviewers:**
- Understand intent, not just code
- Spot design flaws early, before code is written
- Faster reviews (fewer surprises)

**For the team:**
- Decisions are documented and reasoned
- Easier onboarding for new people
- Less "why did we do it this way?" a year later

## The Workflow

```
1. Proposal     → "Here's what I want to build"
2. Design       → "Here's how"
3. Requirements → "Here's what success looks like"
4. Tasks        → "Here's how to build it"
5. Implement    → Build it
6. Archive      → Record the decision
```

Each step produces a document. Documents are **always editable**—if the design changes mid-implementation, you update the design document and everyone knows.

## Real Example

**Without specs:**
```
"Add a new API endpoint for user preferences"
↓ [code]
PR review: "Wait, should this be versioned?"
"I didn't think of that..."
↓ [rework]
Merged, but now there's tech debt.
```

**With specs:**
```
Proposal: "Add /user/preferences endpoint for settings not in profile"
↓ Design: "Versioned at /v1/user/preferences. Schema:..."
↓ Specs: "MUST accept JSON. Edge case: what if setting is invalid?"
↓ Implementation: Straightforward; tradeoffs already decided
↓ Review: "Design is solid. Code matches design."
↓ Merged cleanly
```

## SSD in This Repository

This project uses **OpenSpec**, which automates the spec workflow:

- **Specs** live in `openspec/specs/` as Markdown
- **Changes** (proposals, designs, tasks) live in `openspec/changes/`
- **Archive** preserves old changes with dates
- **CLI** helps manage the workflow; AI agents help draft artifacts
- **Delta specs** mean you only describe what changes, not rewrite everything

See [OpenSpec How-To](openspec-howto.md) for practical examples.
