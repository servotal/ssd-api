# SDD API

Base template of **Spec-Driven Development (SDD)** for **python APIs** — HTTP services exposing
a REST/JSON interface described by an **OpenAPI 3** contract, built spec-first with
**Connexion 3** over ASGI (`AsyncApp`, no Flask) and served by **gunicorn + the uvicorn worker** (CRUD services,
façades over other systems, query APIs, metrics collectors). It is the combination of
[OpenSpec](https://github.com/Fission-AI/OpenSpec) (the specs/changes/tasks engine) and
[lidr-specboot](https://github.com/LIDR-academy/lidr-specboot) (standards + AI agents), already
reconciled and verified against the installed versions, so the work of aligning commands and
symlinks is not redone every time.

This repo **is not a product**: it is the shared SDD base for python-API projects. Each API repo
adds it as a **git submodule** (it is not copied) and exposes its content at the project root
via symlinks. Anything that is specific to a given API (its OpenAPI spec, its configuration,
its resources and persistence) is created **locally in that API**, never here.

These standards are **API-agnostic**: `docs/api-standards.md` describes the skeleton
(OpenAPI contract → thin handlers → pure services → adapters, booted by `core/`), not any one
API's domain. The reference implementation of the skeleton is
`Examples/hello-api` in this library. For command-line batch/long-running processes use
the sibling **`sdd-job`** instead.

## What it resolves vs the original specboot

- **OpenSpec version pinned**: 1.5.0. Its commands (`/opsx:propose`, `/opsx:apply`,
  `/opsx:archive`, `/opsx:explore`, `/opsx:sync`) replace the `/new`, `/ff`, `/apply`,
  `/verify`, `/archive` documented by the original specboot (written against ~1.3.1).
- **`/verify` merged into `/adversarial-review`**: OpenSpec 1.5.0 removed the standalone
  `/verify` command. The skill `ai-specs/skills/adversarial-review/SKILL.md` was extended with a
  "Step 0 — Mechanical verification" (completed tasks, tests/lint/typecheck, spec validation,
  scenario coverage) that runs before the adversarial pass.
- **Complete symlinks under `.claude/`**: `openspec init` generates its own skills
  (`openspec-*`) in `.claude/skills/`; here the specboot skills and agents that `openspec init`
  does not ship are additionally linked (relative symlink into `ai-specs/`) — `enrich-us`,
  `commit`, `adversarial-review`, `code-auditing`, `using-git-worktrees`, `writing-skills`,
  `update-docs`, `explain`, `meta-prompt`, `show-spec-working`, `sync-agent-symlinks`, and the
  agents `api-developer`/`product-strategy-analyst` — without overriding OpenSpec's native ones.
- **Multi-agent still supported — today only Claude is configured**: config files that were not
  in use were dropped (`.cursor/`, `.vscode/`, `codex.md`, `GEMINI.md`), but the multi-copilot
  **pattern was not removed**. `AGENTS.md` is a symlink to `docs/agents-standards.md` (how an AI
  agent must operate here), not to `docs/base-standards.md` (the project in general).
  `CLAUDE.md` is the only real exception (its own file) because it is the only active agent.
  See **"Multi-agent: how to add another copilot"** below.
- **`openspec/config.yaml`** of each API points to `docs/`, `ai-specs/` and the API's OpenAPI
  spec. The shared `*-standards.md` are filled in **here** (inherited by all);
  `docs/data-model.md`, the OpenAPI spec and the API's own `README.md` are filled in **per API**
  (local). See "HOW TO USE" below.
- **API-specific verification**: `docs/openspec-tasks-mandatory-steps.md` makes the agent
  validate the OpenAPI spec, check that every operation resolves, run the tests, and then start
  the server locally and exercise the changed endpoints over HTTP — never against a non-local
  environment.
- **`ai-specs/specboot-instructions.md`**: a copy of specboot's original `README.md`, with a note
  at the top mapping its documented flow to this repo's real flow.

The full original specboot document is kept in
[`SPECBOOT-UPSTREAM.md`](SPECBOOT-UPSTREAM.md) /
[`ai-specs/specboot-instructions.md`](ai-specs/specboot-instructions.md).

## Workflow (resolved for this repo)

1. `/enrich-us <ticket or text>` — refine a story/idea (reads Jira if given an ID).
2. `/opsx:propose <name-or-description>` — create the change with proposal.md + design.md + tasks.md.
3. `/opsx:apply <change>` — implement the tasks one by one, contract first.
4. `/adversarial-review <change>` — mechanical verification (tests/lint/spec/operation resolution/tasks) + adversarial review.
5. `/opsx:archive <change>` — archive the completed change.
6. `/commit` — focused commit + Pull Request.

## Available skills

The 16 skills exposed under `.claude/skills/` (symlinks into `ai-specs/skills/`, except the
`openspec-*` ones native to `openspec init`), grouped by function:

```mermaid
flowchart TB
    subgraph Flow["Main OpenSpec flow (daily use)"]
        direction TB
        enrich["enrich-us<br/>Refine story/ticket, reads Jira"]
        propose["openspec-propose<br/>opsx:propose creates the full change"]
        apply["openspec-apply-change<br/>opsx:apply implements the tasks"]
        adversarial["adversarial-review<br/>Verification + adversarial review"]
        archive["openspec-archive-change<br/>opsx:archive archives the change"]
        commit["commit<br/>Focused commit + Pull Request"]
        enrich --> propose --> apply --> adversarial --> archive --> commit
    end

    subgraph Aux["OpenSpec auxiliaries"]
        explore["openspec-explore<br/>Explore ideas before a change"]
        sync["openspec-sync-specs<br/>Sync specs without archiving"]
    end

    subgraph Maint["Maintaining the SDD itself"]
        symlinks["sync-agent-symlinks<br/>Align symlinks after skill changes"]
        writing["writing-skills<br/>Create or edit skills"]
        worktrees["using-git-worktrees<br/>Isolated workspace per feature"]
    end

    subgraph Quality["Quality and documentation"]
        audit["code-auditing<br/>Code quality audit"]
        docs["update-docs<br/>Update technical documentation"]
    end

    subgraph General["General utilities"]
        explain["explain<br/>Explain concepts with mental models"]
        meta["meta-prompt<br/>Rewrite prompts, best practices"]
        demo["show-spec-working<br/>Live demo of an endpoint or spec"]
    end
```

## Multi-agent: how to add another copilot

This SDD is designed for several **simultaneous** agents, not just one. Today only `CLAUDE.md`
exists because `Claude` is the only active agent. The rule is always the same:

> **How any agent must operate → `AGENTS.md`** (symlink to `docs/agents-standards.md`).
> **What this project is in general → `docs/base-standards.md`** (principles, python-API
> architecture, language). **Rules specific to one agent → its own file**, additive over
> `AGENTS.md`, never duplicating the general rules.

### Case 1 — a code agent with a root-file convention (like Claude)

1. Create `cursor.md` (or `.cursor/rules/...`) at the repo root **with only what is specific to
   that agent** — don't repeat `AGENTS.md` there.
2. Start it like `CLAUDE.md`: "Read `AGENTS.md` first; this is additive."
3. Symlinks under `.claude/` → `.cursor/` are managed by the `sync-agent-symlinks` skill.

### Case 2 — an agent without project-file access (e.g. an image agent)

Put the shared guidance in a new `docs/*-standards.md` (inherited) and the agent-specific
persona in `ai-specs/agents/<name>.md` (same pattern as `api-developer.md` /
`product-strategy-analyst.md`). Whoever operates the agent combines the two.

### What NOT to do

- Don't create `codex.md`/`GEMINI.md`/`cursor.md` "just in case" without a real agent using them.

## HOW TO USE — what is inherited and what is created per API

The short rule: **if a doc describes how python APIs work in general, it lives here
(inherited). If it describes what a specific API is, it lives in the API (local).**

```mermaid
flowchart TB
    subgraph General["sdd-api — Shared (submodule)"]
        A1["AGENTS.md<br/>Symlink to agents-standards.md"]
        A1b["agents-standards.md<br/>How an AI agent must operate"]
        A2["base-standards.md<br/>Core principles + python-API architecture"]
        A3["api-standards.md<br/>OpenAPI contract, entrypoints, handlers/services, config, testing, security"]
        A2i["infrastructure-standards.md<br/>Container, gunicorn/uvicorn, probes, secrets, CI/CD"]
        A5["documentation-standards.md<br/>Documentation structure"]
        A6["development_guide.md<br/>Local setup + running the API"]
        A7["openspec-tasks-mandatory-steps.md<br/>Required steps in tasks.md (local server + HTTP verification)"]
        A8["ai-specs/skills<br/>SDD flow: enrich-us, commit..."]
        A9["ai-specs/agents<br/>Personas: api-developer, product-strategy-analyst"]
    end

    subgraph Local["an API (example) — Local (per project)"]
        B1["README.md<br/>Description of the actual API"]
        B2["data-model.md<br/>Config, resources, persistence"]
        B4["&lt;api_package&gt;/swagger/api.yaml<br/>The OpenAPI contract"]
        B3["configs/<br/>config.&lt;env&gt;.*, setup.yaml"]
        B5["Dockerfile<br/>Per the infrastructure standard"]
        B6["openspec/<br/>Its own changes, specs and config"]
    end

    General -. "git submodule + symlinks" .-> Local
```

### Inherited — lives here, reaches the API via submodule + symlink (don't edit in the API)

| File in the API | Symlink to | What it is |
|---|---|---|
| `AGENTS.md` | `sdd-api/AGENTS.md` (itself a symlink to `docs/agents-standards.md`) | How any AI agent must operate: skills, symlinks, OpenSpec flow |
| `CLAUDE.md` | `sdd-api/CLAUDE.md` | Real file — only what is specific to Claude Code, additive over `AGENTS.md` |
| `docs/agents-standards.md` | `sdd-api/docs/agents-standards.md` | The real file `AGENTS.md` points to |
| `docs/base-standards.md` | `sdd-api/docs/base-standards.md` | Core principles: TDD, naming, language, python-API architecture, links |
| `docs/api-standards.md` | `sdd-api/docs/api-standards.md` | How to build the API: OpenAPI contract, entrypoints, handlers/services/adapters, config, logging, health/metrics, testing, security |
| `docs/infrastructure-standards.md` | `sdd-api/docs/infrastructure-standards.md` | Container image, gunicorn/uvicorn runtime, orchestration and probes, secrets, CI/CD |
| `docs/documentation-standards.md` | `sdd-api/docs/documentation-standards.md` | How to maintain documentation |
| `docs/development_guide.md` | `sdd-api/docs/development_guide.md` | Dev environment setup + running the API |
| `docs/openspec-tasks-mandatory-steps.md` | `sdd-api/docs/openspec-tasks-mandatory-steps.md` | Mandatory steps in `tasks.md` (branch, contract, tests, local HTTP verification, docs) |
| `docs/rationals/` | `sdd-api/docs/rationals` | The *why* behind the boot/config pattern |
| `ai-specs/` | `sdd-api/ai-specs` | AI skills and agents (`enrich-us`, `commit`, `adversarial-review`, `api-developer`...) |

To change any of these, **edit here** (in `sdd-api`, `main` branch), then update the submodule
in each API.

### Local — created and edited in each API, never here

| File | What it is |
|---|---|
| `<api_package>/swagger/api.yaml` | The API's **OpenAPI contract** |
| `docs/data-model.md` | The API's **configuration, resources and persistence model** |
| `configs/` (`config.<env>.*`, `setup.yaml`) and `<api_package>/configs/logging.json` | That API's config, runtime wiring and logging config |
| `Dockerfile`, `.dockerignore` | Built from the template in `infrastructure-standards.md` |
| `openspec/` (`config.yaml`, `changes/`, `specs/`) | That API's own proposals/tasks/specs history |
| `README.md` | The real description of that API (how to run it, its endpoints) |

### Set up a new API from scratch

```bash
# 1. Inside the API repo (already with git init and openspec init --tools claude):
git submodule add <sdd-api-repo-url> sdd-api

# 2. Symlinks at the root:
ln -s sdd-api/CLAUDE.md CLAUDE.md
ln -s sdd-api/AGENTS.md AGENTS.md
ln -s sdd-api/ai-specs ai-specs

# 3. Symlinks in docs/ (inherited):
mkdir -p docs && cd docs
for f in base-standards.md agents-standards.md api-standards.md infrastructure-standards.md documentation-standards.md development_guide.md openspec-tasks-mandatory-steps.md; do
  ln -s "../sdd-api/docs/$f" "$f"
done
ln -s ../sdd-api/docs/rationals rationals
cd ..

# 4. Local files (create by hand, API-specific; start from Examples/hello-api):
#    <api_package>/swagger/api.yaml, docs/data-model.md (from the template),
#    configs/config.<env>.yaml, configs/setup.yaml, <api_package>/configs/logging.json,
#    Dockerfile + .dockerignore

# 5. openspec/config.yaml: reference both groups (use this repo's config.yaml as a base)
```

### Clone an API that already uses this submodule

```bash
git clone --recurse-submodules <api-repo-url>
# or if already cloned without --recurse-submodules:
git submodule update --init
```

### Update the submodule to the latest sdd-api in an API

```bash
cd sdd-api && git pull origin main && cd ..
git add sdd-api
git commit -m "chore: bump sdd-api submodule"
```
