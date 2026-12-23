# Development Guide

This documentation site is built with [Zensical](https://zensical.org/), the successor to Material for MkDocs. Zensical reads the existing `mkdocs.yml`, so the configuration format is unchanged. Python dependencies are managed with [uv](https://docs.astral.sh/uv/), and common tasks run through [just](https://github.com/casey/just).

## Prerequisites

- Python 3.12+
- uv
- just
- Node.js 22.20.0 or newer with npm
- The local `ad-internal-docs-cli` checkout at the path declared in [pyproject.toml](pyproject.toml)

## Setup

```bash
just install
uv run zensical --version
./node_modules/.bin/openspec --version
```

`just install` installs Zensical through `uv sync`, installs OpenSpec 2.4.1 from `package-lock.json`, and enables the Git hooks for this checkout.

If your shell uses `direnv`, run `direnv allow` once from the repo root. That lets you run `openspec` directly inside the checkout. `direnv` restores your previous `PATH` when you leave.

## Running the Site

```bash
just serve              # http://127.0.0.1:8000
just serve 8080         # custom port
just serve-external     # listen on 0.0.0.0:8001 (reachable from other devices)
just dev                # uv sync + serve
```

## Building and Validating

```bash
just build          # uv run zensical build --clean
just check          # build and report broken links and missing anchors
just check-strict   # build with --strict (aborts on warnings)
just clean          # remove site/ and .cache/
```

Run `just check` after moving or renaming pages: it reports every link whose target page or anchor no longer exists. `just check-strict` fails on any warning.

## Automatic Checks

The same strict build (`zensical build --clean --strict`) runs in two places, so broken links and missing anchors can't land:

- **Pre-commit hook** — [.githooks/pre-commit](.githooks/pre-commit) runs when a commit touches `docs/`, `mkdocs.yml` or `main.py`, and blocks the commit if the build has warnings. Enable it once per clone with `just install-hooks` (`just install` does it too); it sets `git config core.hooksPath .githooks`. Skip it for a single commit with `git commit --no-verify`.
- **GitHub Actions** — [.github/workflows/docs-check.yml](.github/workflows/docs-check.yml) runs on pushes to `develop` and `main`, on every pull request, and on demand. Because `pyproject.toml` contains a local-path dependency (`ad-docs`) that only exists on the author's machine, CI doesn't run `uv sync`: it installs only Zensical, at the version pinned in `uv.lock`.

## Available Just Commands

The root `justfile` imports `justfile.zensical`, which holds the site recipes. Run `just` with no arguments to list them all.

| Command | What it does |
|---------|--------------|
| `just install` | Install Zensical and the locked OpenSpec CLI, then enable the Git hooks |
| `just install-hooks` | Enable the git hooks only |
| `just serve [port]` | Start the development server |
| `just serve-external` | Start the server on all interfaces |
| `just build` | Build the site into `site/` |
| `just check` / `just check-strict` | Validate the build |
| `just update` | Upgrade dependencies (`uv sync --upgrade`) |
| `just deps` | Show installed Python packages |
| `just clean` | Remove build artifacts |
| `just dev [port]` | Install and serve |
| `just deploy [branch]` | Manual deploy to Cloudflare Pages (preview by default; `main` = production) |

## Configuration

- **`mkdocs.yml`** — site configuration, theme, Markdown extensions, plugins and the `nav` tree. When you move or rename a page, update its `nav` entry too.
- **`.mkdocsignore`** — legacy files excluded from the build.
- **`.cache/`** — Zensical build cache (git-ignored).
- **`pyproject.toml`** / **`uv.lock`** — Python dependencies.
- **`package.json`** / **`package-lock.json`** — repository-local OpenSpec CLI and its locked dependencies.

Plugins configured in `mkdocs.yml`, all implemented natively by Zensical:

- `search`
- `tags` — tags from page front matter, listed on [docs/tags.md](docs/tags.md)
- `gh-admonitions` — renders GitHub-style alerts (`> [!NOTE]`, `> [!WARNING]`, …) as admonitions
- `macros` — loads macros from `main.py`

## Links and Macros

Link pages with plain, relative Markdown links. Index pages add the target's title and a one-line abstract as static text:

```markdown
- [How-to: Pull images in K8S clusters from Amazon ECR](k8s-registry-auth-howto.md): Pull ECR images from EKS and non-AWS clusters.
```

The former `link_with_abstract` macro has been removed: Zensical's macros environment does not expose the current page, so relative paths could not be resolved. Plain links also work on GitHub and in Obsidian. See [the linking rule](guidelines/content/linking.md).

`main.py` still defines `github_code_ref(repo_path, start_line, end_line, language)`, which renders a link to lines in a GitHub repository. Pages that contain literal `{{ ... }}` (for example Helm templates) need `render_macros: false` in their front matter.

## Tags

Add tags in the page front matter:

```yaml
---
tags:
  - content/howto
  - tech/kubernetes
---
```

Tagged pages are listed on the [Tags](docs/tags.md) page.

## Project Structure

```
.
├── docs/                 # Documentation source (Markdown)
│   ├── dev/              # Technical notes, grouped by topic (aws/, kubernetes/, nix/, ...)
│   │   └── ai/spec-driven-development/ # Guides to spec-driven development and OpenSpec
│   ├── nicola-routines/  # Personal routines system
│   ├── images/           # Images
│   ├── stylesheets/      # extra.css
│   ├── index.md          # Home page
│   └── tags.md           # Tags index
├── guidelines/           # Content and site rules for humans and agents (index: CONTENT.md)
├── .agents/skills/       # Agent skills: source (Codex reads it directly)
├── .claude/skills/       # Claude Code skills (symlinks to .agents/skills)
├── openspec/             # Spec-driven development: specs, changes, archive, config
├── CONSTITUTION.md       # Non-negotiable project principles
├── main.py               # Macros (github_code_ref)
├── mkdocs.yml            # Site configuration (read by Zensical)
├── justfile              # Entry point, imports justfile.zensical
├── justfile.zensical     # Site recipes
├── pyproject.toml        # Python dependencies
└── site/                 # Generated site (build output)
```

## Contributing Content

Follow the content guidelines listed in [CONTENT.md](CONTENT.md). In short:

1. Classify each page using the Diátaxis framework (tutorial, how-to, reference, explanation) and name it accordingly (for example `*-howto.md`, `*-explanation.md`).
2. Use GitHub Flavored Markdown and GitHub-style alerts.
3. Add the page to `nav` in `mkdocs.yml` when it should appear in the navigation.
4. Use plain relative Markdown links (no `[[wikilinks]]`).
5. Preview with `just serve` and validate with `just check`.

## AI Agents Setup

Agent instructions live in [AGENTS.md](AGENTS.md): what each agent must read, where the skills are,
and which MCP servers to connect. Cursor follows the same entry point and uses
[CONTENT.md](CONTENT.md) to find applicable content and site guidelines.

### Connect the MCP servers

The list of servers and their purpose is in the MCP table in [AGENTS.md](AGENTS.md#mcp-servers).

- **Claude Code**: servers such as ClickUp are claude.ai connectors. Connect them once in claude.ai
  under *Settings → Connectors*. If a session starts with a connector unauthenticated, run `/mcp`,
  pick the server (e.g. *claude.ai ClickUp*) and log in. `claude mcp list` shows the status.
- **Codex**: add and log in to each server (OAuth):
  ```bash
  codex mcp add clickup --url https://mcp.clickup.com/mcp
  codex mcp login clickup
  codex mcp list
  ```

### Skills

**Project Skills (non-OpenSpec):**

- Have **one source**: `.agents/skills/<name>/SKILL.md`, which Codex reads directly.
- Claude Code reads `.claude/skills/`, where each project skill is a relative symlink:
  ```bash
  ln -s ../../.agents/skills/<name> .claude/skills/<name>
  ```
- To add a skill: create `.agents/skills/<name>/SKILL.md` (front matter `name` and `description`,
  then the instructions, in English), add the symlink, and list it in [AGENTS.md](AGENTS.md#skills).

**OpenSpec Skills:**

- The checkout includes the generated skills in `.agents/skills/`. Codex and Cursor read them directly. Claude Code uses the relative links in `.claude/skills/`.
- Run `npm exec -- openspec update` after a CLI upgrade to refresh the built-in skills.

## OpenSpec: Spec-Driven Development

Use **OpenSpec** for changes to tooling, CI/CD, deployment, site structure, or architecture. Follow [CONTENT.md](CONTENT.md) for ordinary content edits. See [Spec-Driven Development](docs/dev/ai/spec-driven-development/index.md) for complete guides.

After `just install`, use `npm exec -- openspec` for OpenSpec CLI commands in this checkout, for example `npm exec -- openspec list`.

### Quick Start

In Claude Code or Cursor, enter `/openspec-propose add GitHub Actions security scanning` in the agent chat. In Codex, enter `$openspec-propose add GitHub Actions security scanning`.

Review the planning artifacts, then use `openspec-apply-change`. Once checks pass, use `openspec-archive-change` to finalize the change.

To configure another agent for this checkout, run `npm exec -- openspec init --scope project --tools claude,codex,cursor` with the tool IDs you want to enable.

### OpenSpec Directory Structure

```
openspec/
├── specs/                     # Source of truth: current system behavior
│   ├── agent-setup/
│   │   └── spec.md
│   ├── content-skill/
│   │   └── spec.md
│   └── learning-task-skill/
│       └── spec.md
│
├── changes/                   # Proposed modifications (work in progress)
│   ├── <change-name>/
│   │   ├── proposal.md
│   │   ├── design.md
│   │   ├── specs/            # Delta specs (what changes)
│   │   └── tasks.md
│   │
│   └── archive/              # Finished changes (preserved for history)
│       └── YYYY-MM-DD-<change-name>/
│
└── config.yaml              # Project configuration (context, rules, guidance)
```

### Commands and Skills

| Command or skill | Purpose |
|---|---|
| `openspec init` | Initialize for this project (one-time) |
| `openspec list` | Show specs and changes |
| `openspec show <name>` | Display a spec or change |
| `openspec-propose` | Draft the planning artifacts for a change |
| `openspec-apply-change` | Implement the change and check off tasks |
| `openspec-archive-change` | Merge delta specs and archive the change |
| `openspec config` | View/edit project configuration |
| `openspec doctor` | Health check |

See [OpenSpec Command Reference](docs/dev/ai/spec-driven-development/openspec-command-reference.md) for complete reference.

### Workflow

1. **Propose** with `openspec-propose`. Describe what you want to build, for example, “Add a new Python linter.” Use `npm exec -- openspec new change <name>` to create a change manually.
2. **Review**: Check proposal, design, specs, tasks; adjust if needed
3. **Apply** with `openspec-apply-change` to implement the tasks.
4. **Verify**: Run checks
   ```bash
   just check-strict              # For documentation
   npm test && npm run lint       # For code
   ```
5. **Archive** with `openspec-archive-change`, or run `npm exec -- openspec archive add-new-linter`. Follow the [commit workflow](AGENTS.md#commit-workflow) before committing and pushing.

### Key Principles

- **Delta specs**: Only describe what changes, not full rewrites
- **Markdown-based**: Specs are plain Markdown files in Git
- **Always editable**: Any artifact can be revised mid-implementation
- **History preserved**: Archived changes include full reasoning
- **Multiple tools**: Skills work in Claude Code, Cursor, Codex, GitHub Copilot, etc.

## Deployment

The site is deployed to [Cloudflare Pages](https://developers.cloudflare.com/pages/) and protected with [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/applications/), so only allowed people can open it.

- **Production branch:** `main`. GitHub Actions builds the site and, on every push to `main`, uploads `site/` with `wrangler pages deploy` (job `deploy` in [.github/workflows/docs-check.yml](.github/workflows/docs-check.yml)).
- **Safety switch:** the deploy job runs only when the repository variable `CLOUDFLARE_PAGES_DEPLOY` is `true`. Turn it on only after Access protects the domain, so the site is never published unprotected.
- **Manual deploy:** `just deploy` publishes a preview (`just deploy main` publishes production). It needs `npx wrangler login` once.

### One-time setup

Do these steps in order. The site must be protected before the first deployment.

1. **Create the Pages project** (direct upload, no Git integration: GitHub Actions does the build):
   ```bash
   npx wrangler login
   npx wrangler pages project create nik-kh --production-branch main
   ```
   Production URL: `https://nik-kh.pages.dev`.
2. **Set up Cloudflare Zero Trust**: in the dashboard open *Zero Trust*, pick a team name (ours: `brisotto`, login page `brisotto.cloudflareaccess.com`) and the Free plan (up to 50 users). Then add the *One-time PIN* login method (code by email): *Zero Trust → Integrations → Identity providers → Add new identity provider → One-time PIN*. New organizations do not have it by default.
3. **Protect the site with Access**, using the [`cf` CLI](https://developers.cloudflare.com/cf/). The dashboard form for self-hosted applications only lists domains in your own zones, so it cannot select `*.pages.dev`; the API accepts it.
   ```bash
   npx cf auth login                               # separate login from wrangler
   npx cf zero-trust identity-providers list       # note the id of the "onetimepin" provider

   # Reusable Allow policy: who may read the site
   npx cf zero-trust access policies create --body '{
     "name": "nik-kh: allow Nicola", "decision": "allow", "session_duration": "24h",
     "include": [{"email": {"email": "nicola@brisotto.me"}}]}'

   # One application for production and every preview deployment
   npx cf zero-trust access applications create --body '{
     "name": "nik-kh", "type": "self_hosted", "domain": "nik-kh.pages.dev",
     "destinations": [{"type": "public", "uri": "nik-kh.pages.dev"},
                      {"type": "public", "uri": "*.nik-kh.pages.dev"}],
     "allowed_idps": ["<one-time-pin id>"], "auto_redirect_to_identity": true,
     "session_duration": "24h", "policies": [{"id": "<policy id>", "precedence": 1}]}'
   ```
   To allow more people, add `{"email": {"email": "..."}}` entries to the policy with `npx cf zero-trust access policies update`.
   Check: `curl -sI https://nik-kh.pages.dev` must answer `302` to `brisotto.cloudflareaccess.com`.
4. **Create an API token**: *My Profile → API Tokens → Create Token → Custom token*, permission *Account → Cloudflare Pages → Edit*.
5. **Add GitHub secrets and variables** (*Settings → Secrets and variables → Actions*):
   - Secret `CLOUDFLARE_API_TOKEN`: the token from step 4.
   - Secret `CLOUDFLARE_ACCOUNT_ID`: shown in the dashboard under *Workers & Pages*.
   - Variable `CLOUDFLARE_PAGES_PROJECT`: optional, defaults to `nik-kh`.
   - Variable `CLOUDFLARE_PAGES_DEPLOY` = `true`: set this last, after checking step 3.
6. **Deploy**: merge `develop` into `main` and push. Then open `https://nik-kh.pages.dev` in a private window: it must ask for the Cloudflare Access login.
