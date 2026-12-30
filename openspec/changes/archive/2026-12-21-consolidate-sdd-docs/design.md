# Design

## Context

The four articles already use sibling-relative links. Moving them together preserves those links. The landing page currently sits at `docs/spec-driven-development/index.md` and also contains repository policy and quick-start commands. See [the proposal](proposal.md) for the scope.

## Goals / Non-Goals

**Goals**

- Move the five pages and repair their incoming links in one change.
- Preserve the in-progress SDD explanation and each article's existing role.

**Non-Goals**

- Revising the OpenSpec examples or reorganizing other AI pages.

## Decisions

### Put the five pages at one level

All destination files are under `docs/dev/ai/spec-driven-development/`.

| Current path | Destination filename | Diátaxis type |
| --- | --- | --- |
| `docs/spec-driven-development/index.md` | `index.md` | Reference |
| `docs/dev/ai/spec-driven-development-explanation.md` | `spec-driven-development-explanation.md` | Explanation |
| `docs/dev/ai/openspec-explanation.md` | `openspec-explanation.md` | Explanation |
| `docs/dev/ai/openspec-howto.md` | `openspec-howto.md` | How-to |
| `docs/dev/ai/openspec-command-reference.md` | `openspec-command-reference.md` | Reference |

A nested OpenSpec directory would add another navigation level for three pages. A flat section preserves the existing sibling links and makes the conceptual distinction through the page titles and reading order.

### Give the index a single job

Reuse the existing landing page as a concise directory with one entry per companion page. Use each page's existing title and abstract. Check the existing how-to and `DEVELOPMENT.md` for equivalent quick-start steps and policy before removing the duplicates from the landing page. Refer to the repository-root `DEVELOPMENT.md` by name from the built docs, since it is outside the site source directory.

Add the index and its four companion pages under **AI & Tools → Spec-Driven Development** in `mkdocs.yml`. Link to the same index from `docs/dev/ai/ai_index.md`, `README.md`, `AGENTS.md`, and `DEVELOPMENT.md`. Update the separate command reference link and the project tree in `DEVELOPMENT.md` as part of the move.

## Risks / Trade-offs

- The strict build covers site links, while root Markdown files need a separate check. Search for old paths and verify each changed repository link resolves.
- Published URLs will change. The proposal records this compatibility impact and scopes the migration to repository-controlled links.
- The explanation has pending edits. Move the working copy and review the diff to confirm those edits survive.

## Migration Plan

Move the pages, rewrite the index, and update links and navigation together. Run the strict build and verify that the rendered index and sidebar lead to the same four articles. If reverted after release, revert the moves and link updates together.
