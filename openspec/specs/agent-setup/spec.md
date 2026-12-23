# Specification: Agent Setup and Configuration

**Created**: 2026-12-19  
**Status**: Active

## Purpose

Configure Claude Code, Codex, Cursor, and future coding agents with consistent access to this repository's guidance: MCP servers (ClickUp, Linear), project constitution and principles, content guidelines, and development practices.

## Scenarios

### Scenario 1: New Machine Setup

A developer sets up the repository on a new machine. Following `DEVELOPMENT.md`, they:
1. Run `just install` to install the local CLI and use the skills included in the checkout
2. Connect required MCP servers (ClickUp for personal tasks, Linear for company work)
3. Start a new Claude Code or Cursor session
4. The agent automatically has access to constitution, content rules, and project guidance

**Expected outcome**: The agent can cite `CONSTITUTION.md`, content rules from `guidelines/`, and knows which MCP servers are available for which tasks.

### Scenario 2: New Agent Introduction

A developer tries a new coding agent (e.g., GitHub Copilot). Following the setup guide:
1. Run `npm exec -- openspec init --scope project --tools claude,codex,github-copilot` to configure the project skills
2. Connect required MCP servers in the new agent
3. The new agent reads the same `AGENTS.md` and guidance files

**Expected outcome**: The new agent has the same context as Claude Code and Cursor.

### Scenario 3: MCP Server Connection Error

Developer runs an operation that requires ClickUp (e.g., creating a learning task), but the ClickUp MCP server is not connected.

**Expected outcome**: The agent clearly explains which MCP server is needed, where it's configured, and how to connect it.

## Requirements

### Requirement: R1-ClickUp Configuration

The repository SHALL satisfy the following requirement.

ClickUp MCP server endpoint and authentication method documented in `DEVELOPMENT.md` with clear steps for Claude Code and Codex.

#### Scenario: Configuring ClickUp

- **WHEN** a Claude Code or Codex user configures ClickUp
- **THEN** the development guide provides the endpoint and authentication steps

### Requirement: R2-Linear Configuration

The repository SHALL satisfy the following requirement.

Linear MCP server documented; usage boundary clearly marked (personal tasks use ClickUp, company work uses Linear, never mixed).

#### Scenario: Choosing a work tracker

- **WHEN** a developer checks which tracker to use
- **THEN** the documentation directs personal tasks to ClickUp and company work to Linear

### Requirement: R3-Skill Locations

The repository SHALL satisfy the following requirement.

Document where project skills live for each agent:
- Claude Code: `.claude/skills/`
- Codex: `.agents/skills/`
- Cursor: `.agents/skills/`
- OpenSpec-generated project skills: `.agents/skills/openspec*/`, with relative links in `.claude/skills/` for Claude Code

#### Scenario: Locating skills

- **WHEN** a developer looks up skill locations
- **THEN** the documentation identifies the locations for Claude Code, Codex, Cursor, and generated OpenSpec skills

### Requirement: R4-Agent Instructions

The repository SHALL satisfy the following requirement.

`AGENTS.md` contains "Project guidance" section with:
- Link to `CONSTITUTION.md`
- Link to `CONTENT.md` (content guidelines)
- Link to `DEVELOPMENT.md` (setup and tools)
- Table of MCP servers with purpose, using skill, and boundary
- How to add a new skill

#### Scenario: Reading project guidance

- **WHEN** an agent opens `AGENTS.md`
- **THEN** it can find the governing files, MCP server boundaries, and instructions for adding a skill

### Requirement: R5-OpenSpec Documentation

The repository SHALL satisfy the following requirement.

Quick reference in `DEVELOPMENT.md` for OpenSpec CLI commands (`openspec init`, `openspec list`) and skills (`openspec-propose`, `openspec-apply-change`, `openspec-archive-change`).

#### Scenario: Looking up OpenSpec commands

- **WHEN** a developer checks the development guide
- **THEN** the quick reference covers initialization, listing, proposing, applying, and archiving

### Requirement: R6-Skills

The repository SHALL satisfy the following requirement.

Project skills (non-OpenSpec) are created in one source location:
- **Source**: `.agents/skills/<name>/SKILL.md`
- **Claude Code symlink**: `.claude/skills/<name>` → `../../.agents/skills/<name>`
- **OpenSpec skills**: Installed in `.agents/skills/` by `openspec init --scope project` and refreshed by `openspec update`

#### Scenario: Adding a project skill

- **WHEN** a developer adds a project skill
- **THEN** the source lives in `.agents/skills/` and Claude Code accesses it through the documented symlink

### Requirement: Reproducible OpenSpec CLI setup

The repository MUST declare an exact OpenSpec CLI version. The documented `just install` command MUST install Zensical and the locked OpenSpec CLI into the checkout and enable the repository's Git hooks.

#### Scenario: Setting up development tools from a fresh clone

- **GIVEN** a fresh checkout and the documented development prerequisites
- **WHEN** a contributor runs `just install`
- **THEN** the checkout's OpenSpec executable reports the version declared by the repository
- **AND** Zensical is available via `uv run zensical` and Git uses the repository's `.githooks` directory
- **AND** the dependency lockfile is unchanged

#### Scenario: Using OpenSpec with a repository-local PATH

- **GIVEN** the dependencies are installed and `direnv` is enabled and authorized for this checkout
- **WHEN** a contributor enters the repo or one of its subdirectories
- **THEN** a bare `openspec` command resolves to the checkout's locked executable
- **AND** leaving the repo restores the shell's previous PATH

## Success Criteria

- Developer can follow one documentation section to set up a new machine for all agents
- Each MCP server and skill is documented with its purpose and boundary
- OpenSpec CLI is initialized and documented
- No unconnected servers or missing setup instructions
