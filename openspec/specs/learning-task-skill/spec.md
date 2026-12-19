# Specification: Learning Task Skill

**Created**: 2026-12-19  
**Status**: Active

## Overview

A shared skill available in Claude Code and Codex that creates personal learning tasks in ClickUp. Only on explicit request; never unprompted. Always shows a preview and waits for confirmation before creating anything.

## Scenarios

### Scenario 1: Create a Learning Task

Developer is studying a topic and asks Claude Code: "Create a learning task for Go generics."

1. Agent prepares a task with topic, motivation, description sections
2. Agent shows a preview table (all fields, full description below)
3. Agent searches ClickUp for similar existing tasks
4. Agent waits for confirmation before creating
5. After confirmation, exactly one task appears in the learning list

**Expected outcome**: Task is in ClickUp with the agreed fields; no duplicate tasks; created only after confirmation.

### Scenario 2: Task Already Exists

Developer asks for a learning task on a topic they've already studied:

1. Agent searches for similar tasks in the learning list
2. Agent finds the existing task (even if closed) and shows it
3. Agent offers to update it instead of creating a duplicate
4. Developer can accept the update or create a new one

**Expected outcome**: No duplicates; developer is aware of existing related work.

### Scenario 3: Work-Related Task

Developer asks: "Create a learning task for the new API we're building at Addictive."

1. Agent recognizes this is company work, not personal learning
2. Agent declines to put it in the personal learning list
3. Agent points to Linear for company tasks

**Expected outcome**: Company work goes to Linear, not personal ClickUp list.

### Scenario 4: Suggested Task

While editing documentation, the agent notices an incomplete topic and suggests creating a learning task. Developer hasn't asked for one.

1. Agent can suggest a task
2. Agent does NOT create it unprompted
3. Developer can accept, decline, or modify the suggestion

**Expected outcome**: Suggestion is offered but only created after explicit confirmation.

## Requirements

**R1-ClickUp List**: Tasks are created in ClickUp list `901519460495` (ID-based, not name-based, so list renames don't break the skill).

**R2-Explicit Request Only**: The skill creates tasks only on explicit request. Agents may suggest but never create without confirmation.

**R3-Preview**: Before creating, the agent shows:
- A table with every field and its value
- The full description below the table
- Existing similar tasks (if found)

**R4-Confirmation**: After showing the preview, the agent waits for explicit confirmation before creating anything.

**R5-Duplicate Search**: Before creating, the agent searches the learning list (including closed tasks) for similar topics and offers to update instead.

**R6-Task Fields**:
- **Name**: Topic only (e.g., "Go generics")
- **Description**: External resources, related knowledge-base pages (as repository paths and site URLs `https://nik-kh.pages.dev/...`), expected output
- **Motivation** (custom field): 1–2 lines "why learn this"
- **Main Area** (custom field): Proposed by agent (e.g., `programming/go`); only added after confirmation. If no existing option fits, agent may propose new option but does not add without confirmation. If owner declines new option, field stays empty.
- **Status**: List default (`backlog`) at creation; can be changed later by owner or on agent's request (with confirmation)
- **Other fields** (Impact, Reach, Planning, Deadline, priority, start/due dates): Agent asks owner whether to fill each. When conversation suggests a value, agent proposes it (marked as suggestion) but never sets without confirmation. Never sets RICE Index (it's a formula).

**R7-Field Meanings**:
- **Deadline**: Hard deadline by which task must be completed
- **Start date → Due date**: Planned execution time range

**R8-Boundaries**:
- Learning tasks only → Ask which list for other personal tasks
- Company/Addictive tasks → Refuse and point to Linear
- All content in English

**R9-No Back-Links**: Documentation pages do not link back to the learning task (decided case-by-case with owner).

**R10-Authentication**: If ClickUp MCP is not connected, skill clearly explains which server is needed and stops without creating anything.

## Success Criteria

- Creating a learning task takes one request + one confirmation
- Produces exactly one task (0 duplicates) in the learning list
- 0 tasks created without explicit confirmation across all scenarios
- Existing tasks are found and offered for update
- Company tasks are declined with pointer to Linear
- If ClickUp is not connected, skill explains clearly and stops
