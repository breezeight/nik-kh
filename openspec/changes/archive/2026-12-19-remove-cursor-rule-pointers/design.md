# Design

## Context

All ten tracked Cursor rule files point to existing Markdown guidelines. Their front matter controls Cursor-specific loading. The existing content spec records that behavior in prose, which the OpenSpec CLI reports as zero structured requirements.

## Goals / Non-Goals

**Goals**

- Use the existing applicability column in `CONTENT.md` to route agents to the relevant files.
- Keep the active spec consistent with the new discovery path.

**Non-Goals**

- Cursor skill migration or changes to documentation page content.

## Decisions

- Use the existing root `AGENTS.md` entry point. Keeping even one generic Cursor pointer would retain a second entry point to maintain.
- During implementation, remove the superseded prose about Cursor rule pointers from the existing spec. Archive the structured delta to record the replacement requirement.

## Risks / Trade-offs

- Cursor loses the old auto-loading triggers. Verify applicable guideline discovery in a fresh Cursor session when available and record any verification gap.

## Migration Plan

Delete the tracked pointers and update the guidance in the same commit. Reverting that commit restores the pointers and the previous guidance.
