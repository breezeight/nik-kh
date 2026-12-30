---
title: What is Spec-Driven Development?
abstract: Why write specs, when to use them, and how they fit into collaborative development
---

## Why Specs?

In vibe coding, you give an AI coding agent a short prompt, see what it builds, and steer it with follow-up prompts. That quick feedback loop helps when you're exploring a prototype. As the work grows, each correction can displace an earlier assumption. For example, asking the agent to accept a new preference value could inadvertently change how it handles invalid values if that behavior was only discussed in passing.

Spec-driven development gives the team and the agent a shared record of what the change should achieve. Reviewing it before implementation gives people a chance to question the scope, expected behavior, and criteria for success. [Hari Krishnan, *Vibe Coding vs Spec-Driven Development*](https://intent-driven.dev/blog/2025/12/15/vibe-coding-vs-spec-driven-development/)

## Three Pillars of SDD with Coding Agents

### 1. Give the agent context it can work from

A request like “add a preferences endpoint” leaves much of the behavior open. A spec records the expected inputs and outputs, validation rules, error responses, and edge cases. The team can agree on those details before the agent implements them. For example, requiring an invalid update to preserve the saved preference gives the agent a concrete behavior to implement and reviewers a concrete behavior to test.

### 2. Make architectural decisions explicit

The team can use the agent to explore options and review the tradeoffs before settling on choices that affect other parts of the system. For the preferences API, the **spec** describes what callers can expect, and the **design** explains where validation happens. If the team centralizes validation across several clients, an **architecture decision record (ADR)** can capture the alternatives considered, why the team chose shared validation, and what that means for future clients.

### 3. Keep the spec usable across agents

A spec kept in plain Markdown alongside the code can be read by teammates and by whichever agent works on the project next. When a requirement changes, updating the spec carries that decision forward across sessions and tools. A new agent can pick up the current behavior and acceptance criteria from the repository without needing the original conversation.

## What Is a Spec-Driven Development Framework and What Does It Organize?

The term **spec** (short for specification) is overloaded in
software engineering. Different Spec-Driven Development (SDD)
frameworks interpret it differently, assigning it different
scopes, responsibilities, and relationships with other artifacts.

Rather than imposing a universal definition of a spec, we can
identify the common concerns that an SDD framework aims to address.

An SDD framework provides a structured approach to defining,
implementing, verifying, and evolving software through explicit
specifications.

It organizes information, artifacts, and workflows around the
following concerns:

- **Intent** — Why is the change needed?
- **Scope** — What is included and excluded?
- **Requirements** — What must the system do?
- **Design** — How will the requirements be satisfied?
- **Implementation** — What work is required?
- **Verification** — How do we demonstrate conformance?
- **Evolution** — How are specifications maintained as the system evolves?

Different SDD frameworks address these concerns through their
own terminology, artifact structures, conventions, and workflows.

## When to Use SDD

Use SDD for changes that are:

- **Expensive to undo** — Architecture, CI/CD, deployment, security
- **Cross-cutting** — Changes that affect multiple systems or teams
- **Novel** — Problems you haven't solved the same way before
- **Risky** — Decisions with long-term consequences

**Don't use SDD** for:
- Small, reversible changes (content edits, bug fixes, refactors of existing code)
- Routine maintenance
- Well-understood, repetitive work

## Benefits

### 1. Control amplification

A single design decision can guide changes across hundreds of lines of code. If a team decides to switch a service from PostgreSQL to SQLite while keeping Prisma as its ORM, the agent can use the updated design to plan related changes to the schema, migrations, queries, and tests. The team can then review those changes together against the decision and verify that the service still meets its requirements.

### 2. Context preservation

Project conventions survive across sessions when the team keeps them in the repository. If the project context records that a service uses Pydantic v2, asynchronous FastAPI handlers, and required type hints, teammates and agents can consult the same guidance when starting a change. The team can update that guidance in one place as its conventions evolve.

### 3. Intent fidelity

Explicit requirements make assumptions easier to catch during planning. A request to “add a payments endpoint” leaves the provider open. A spec that calls for Adyen, payments in EUR, and asynchronous status updates via webhooks gives the agent concrete requirements to plan around. Reviewers can check the plan and the implementation against those requirements, reducing the chance of rework after a provider or workflow has already been built in.

## The Workflow

Teams revisit these activities as they learn more about the change:

- **Agree on expected behavior.** Define what the change should do and how to tell whether it works.
- **Work through design decisions.** Choose how the system will meet the requirements and discuss the tradeoffs.
- **Implement the change.** Use the requirements and design to guide the work.
- **Verify the result.** Use tests and review to check the implementation against the agreed behavior.
- **Keep the spec current.** Optionally record changes to the agreed behavior so implementation, tests, and review reflect the same decisions.

For example, implementation might uncover an input the team hadn't considered. The team can agree on how to handle it, update the spec, and verify that behavior as part of the change.

## Preferences API Example

A request to add a user preferences endpoint leaves room for reviewers to disagree about how it should handle an invalid value. A reviewer might expect the API to reject the request, while the implementation silently substitutes a default.

The spec can make the expected behavior explicit:

> If a request submits an invalid preference value, the API returns an error and leaves the saved preference unchanged.

A reviewer can now check both outcomes. With a saved preference of `dark`, a test can submit an unsupported value such as `neon`, assert that the API returns an error, and read the preference back to confirm it is still `dark`. An implementation that returns an error after overwriting the preference would fail that test.
