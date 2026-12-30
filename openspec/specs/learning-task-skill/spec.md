# Specification: Learning Task Skill

**Created**: 2026-12-19  
**Status**: Active

## Purpose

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

### Requirement: R1-ClickUp List

The skill SHALL satisfy the following requirement.

Tasks are created in ClickUp list `901519460495` (ID-based, not name-based, so list renames don't break the skill).

#### Scenario: Creating a confirmed task

- **WHEN** the owner confirms creation
- **THEN** the skill creates the task in ClickUp list `901519460495`

### Requirement: R2-Explicit Request Only

The skill SHALL satisfy the following requirement.

The skill creates tasks only on explicit request. Agents may suggest but never create without confirmation.

#### Scenario: Suggesting a task

- **WHEN** the agent identifies a learning topic without an explicit request
- **THEN** it may suggest a task and waits for an explicit request and confirmation before creating one

### Requirement: R3-Preview

The skill SHALL satisfy the following requirement.

Before creating, the agent shows:
- A table with every field and its value
- The full description below the table
- Existing similar tasks (if found)

#### Scenario: Previewing a task

- **WHEN** a requested task is ready for review
- **THEN** the preview shows every field, the full description, and any similar tasks found

### Requirement: R4-Confirmation

The skill SHALL satisfy the following requirement.

After showing the preview, the agent waits for explicit confirmation before creating anything.

#### Scenario: Waiting for confirmation

- **WHEN** the task preview has been shown
- **THEN** the agent waits for explicit confirmation before creating the task

### Requirement: R5-Duplicate Search

The skill SHALL satisfy the following requirement.

Before creating, the agent searches the learning list (including closed tasks) for similar topics and offers to update instead.

#### Scenario: Finding an existing task

- **WHEN** a similar task exists, including a closed task
- **THEN** the agent finds it and offers to update it

### Requirement: R6-Task Fields

The skill SHALL populate task fields according to the confirmed values and list defaults.

#### Scenario: Populating confirmed fields

- **WHEN** the owner confirms a new task
- **THEN** the task uses the specified name, description, motivation, default status, and approved optional fields
  - **Name**: Topic only (e.g., "Go generics")
  - **Description**: External resources, related knowledge-base pages (as repository paths and site URLs `https://nik-kh.pages.dev/...`), expected output
  - **Motivation** (custom field): 1–2 lines "why learn this"
  - **Main Area** (custom field): Proposed by agent (e.g., `programming/go`); only added after confirmation. If no existing option fits, agent may propose new option but does not add without confirmation. If owner declines new option, field stays empty.
  - **Status**: List default (`backlog`) at creation; can be changed later by owner or on agent's request (with confirmation)
  - **Other fields** (Impact, Reach, Planning, Deadline, priority, start/due dates): Agent asks owner whether to fill each. When conversation suggests a value, agent proposes it (marked as suggestion) but never sets without confirmation. Never sets RICE Index (it's a formula).

### Requirement: R7-Field Meanings

The skill SHALL satisfy the following requirement.

- **Deadline**: Hard deadline by which task must be completed
- **Start date → Due date**: Planned execution time range

#### Scenario: Interpreting dates

- **WHEN** the owner specifies dates
- **THEN** the deadline is treated as a hard cutoff and the start and due dates define the planned execution period

### Requirement: R8-Boundaries

The skill SHALL satisfy the following requirement.

- Learning tasks only → Ask which list for other personal tasks
- Company/Addictive tasks → Refuse and point to Linear
- All content in English

#### Scenario: Routing company work

- **WHEN** the user requests a task for company work
- **THEN** the agent directs the user to Linear

### Requirement: R9-No Back-Links

The skill SHALL satisfy the following requirement.

Documentation pages do not link back to the learning task (decided case-by-case with owner).

#### Scenario: Linking documentation

- **WHEN** a related knowledge-base page is edited
- **THEN** the agent adds a backlink only if agreed with the owner

### Requirement: R10-Authentication

The skill SHALL satisfy the following requirement.

If ClickUp MCP is not connected, skill clearly explains which server is needed and stops without creating anything.

#### Scenario: Missing ClickUp connection

- **WHEN** the ClickUp MCP server is unavailable
- **THEN** the skill explains which server is needed and stops before creating anything

## Success Criteria

- Creating a learning task takes one request + one confirmation
- Produces exactly one task (0 duplicates) in the learning list
- 0 tasks created without explicit confirmation across all scenarios
- Existing tasks are found and offered for update
- Company tasks are declined with pointer to Linear
- If ClickUp is not connected, skill explains clearly and stops
