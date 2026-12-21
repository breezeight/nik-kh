# Tasks

## 1. Consolidate the pages

- [x] 1.1 Move the five pages listed in the design into `docs/dev/ai/spec-driven-development/`. Verify there are five files at the destination, the original paths are gone, and the diff preserves the pending SDD explanation edits.
- [x] 1.2 Rewrite the landing page as a reference index. Verify it lists the four companion pages in the spec's order using their front-matter titles and abstracts. Check that the how-to and `DEVELOPMENT.md` still cover the quick start and repository policy, respectively.

## 2. Update navigation and links

- [x] 2.1 Add the SDD group and its five pages under AI & Tools in `mkdocs.yml` and replace the AI index's four SDD entries with one relative link. Verify the navigation targets exist and both entry points lead to the same index.
- [x] 2.2 Update affected links in `README.md`, `AGENTS.md`, `DEVELOPMENT.md`, and the moved pages, plus the project tree in `DEVELOPMENT.md`. Search for stale paths with `rg` and verify the updated root-level links against the destination files.

## 3. Verify the move

- [x] 3.1 Run `git diff --check` and `just check-strict`. Inspect the built SDD index and sidebar to verify the four article links resolve to the new pages.
