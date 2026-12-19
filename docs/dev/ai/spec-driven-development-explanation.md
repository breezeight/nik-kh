---
title: What is Spec-Driven Development?
abstract: Why write specs, when to use them, and how they fit into collaborative development
---

## Why Specs?

Building software often starts with "here's the code I wrote." If the code is wrong—or the problem was misunderstood—you've already sunk time and effort. By the time others review it, the design is locked in.

Spec-driven development flips this: **decide what to build first, then build it.** The spec becomes a contract: "here's what success looks like, here's how we'll test it, here are the tradeoffs I considered." Only after agreement do you code.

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

See [OpenSpec How-To](../../spec-driven-development/openspec-howto.md) for practical examples.
