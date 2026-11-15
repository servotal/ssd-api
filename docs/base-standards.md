---
description: General engineering standards for this project — principles, architecture, language rules and links to area-specific standards. Applies to anyone/anything touching this codebase, human or AI. For rules specifically about how AI agents should operate in this repo (skills, symlinks, OpenSpec workflow behavior), see agents-standards.md instead.
alwaysApply: true
---

> **Conformance language**: this document is a normative contract — implementers (human or
> AI) generate code and tests directly from it. The key words **MUST**, **MUST NOT**,
> **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**,
> and **OPTIONAL** are to be interpreted as described in
> [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## 1. Core Principles

- **Small tasks, one at a time**: Work in baby steps, one at a time. Agents MUST NOT advance
  more than one step without checking in.
- **Test-Driven Development**: Implementations MUST start with a failing test for any new
  functionality (TDD), per the task's own details.
- **Type Safety**: All code MUST be fully typed — Python via type hints on every signature,
  with dataclasses (stdlib) or Pydantic v2 for structured config/domain records. `mypy` SHOULD
  pass (strict where practical); services MUST NOT use `Any` except at explicit
  boundary-parsing points.
- **Clear Naming**: Variables and functions SHOULD have clear, descriptive names.
- **Incremental Changes**: Changes SHOULD be incremental and focused over large, complex
  modifications.
- **Question Assumptions**: Implementers SHOULD question assumptions and inferences rather
  than silently proceeding on them.
- **Pattern Detection**: Repeated code patterns SHOULD be detected and flagged for
  extraction, not silently duplicated.

## 1.1 Python API Architecture (applies to every API in this repo from day 1)

This SDD targets **python APIs**: HTTP services exposing a REST/JSON interface described by an
OpenAPI 3 document — **not** CLI batch jobs (see `sdd-job` for those) and **not** frontends.
Every API MUST follow this skeleton:

- **Spec-first contract**: the OpenAPI document (`<api_package>/swagger/api.yaml`) is the single
  source of truth for the HTTP surface. Routing and request validation are generated from it by
  Connexion 3; every declared operation MUST resolve to an implemented handler, and nothing is
  served that the spec does not declare. Full detail in [API Standards](./api-standards.md).
- **Layered, dependencies pointing inward**: `core` (environment/config/setup/logger) →
  `api/` handlers (thin HTTP translation) → `services/` (pure business logic, framework-free) →
  `adapters/` behind `Protocol`s (database, external systems). `create_app()` is the
  composition root. Services never import Connexion/Starlette; handlers never contain business
  rules.
- **Two entrypoints**: `python -m <api_package>` (dev server) and the app factory
  `gunicorn '<api_package>.app:main_gunicorn()' -k uvicorn.workers.UvicornWorker` (production).
  The app is ASGI, so the uvicorn worker is REQUIRED. Under gunicorn, application options come
  from `APP_ARGS`, never from `sys.argv`.
- **Configuration & secrets**: config is loaded per environment (`CURRENT_ENV` →
  `config.<env>.{yaml,json}`, required) with a deterministic search order (`CONFIG_DIR` first)
  and an explicit `--configfile` override; runtime *wiring* (`setup.yaml`) is kept separate
  from *business* config. **Secrets MUST come from the environment**, never from committed
  config files, images, or logs.
- **Stateless, concurrent, observable**: the service runs as N worker processes and MUST keep
  no request-spanning state in memory; liveness is fixed and readiness is defined by the
  developer in `api/health.py`; the spec exposes a public `GET <base_path>/health` (only
  `UP`/`DOWN`), `/z/*` probes and `/metrics` stay internal (infrastructure routes only the base
  path).
- **Safe by default**: errors are Problem Details without internal leakage, diagnostic
  endpoints are never exposed in production, CORS origins are explicit, and every non-public
  operation is covered by a spec security scheme.
- **Repo topology**: this repo (`sdd-api`) is the **shared SDD base** — standards, agents, and
  skills — that every API repo consumes as a **git submodule**. API-specific artifacts
  (`data-model.md` describing that API's config/resources/persistence, the OpenAPI spec, the
  API's own README, its `openspec/` history) MUST stay local to each API, never merged back
  into this repo.
- **Agent interaction pattern** (Claude-Code-inspired): agents MUST work in an **ephemeral
  workspace** and produce **curated outputs** — they MUST NOT mutate shared/production state
  directly. Any effectful action (write, publish, delete, deploy, calling a non-local
  environment) REQUIRES **explicit confirmation** before it is persisted — mirrors the
  permission model this SDD tooling itself follows.

## 2. Language Standards
- **English Only**: All technical artifacts MUST use English, including:
    - Code (variables, functions, classes, comments, error messages, log messages)
    - OpenAPI documents (paths, schemas, descriptions)
    - Data schemas and database names
    - Configuration files and scripts
    - Test names and descriptions

- **English or Spanish**: For non-technical artifacts, English SHOULD be preferred, but
  Spanish MAY be used when necessary:
    - Documentation (README, guides)
    - Jira tickets (titles, descriptions, comments)
    - Git commit messages

## 3. Specific standards

For detailed standards and guidelines specific to different areas of the project, refer to:

- [API Standards](./api-standards.md) - Python API architecture, OpenAPI contract, bootstrap and entrypoints, request handling, config, logging, health/metrics, statelessness, persistence, testing, packaging, security
- [Infrastructure Standards](./infrastructure-standards.md) - Container image, gunicorn/uvicorn runtime, orchestration and probes, secret delivery, scaling, and operational best practices for APIs
- [Development Guide](./development_guide.md) - Local environment setup, running the API (dev server, gunicorn, container), and per-environment configuration
- [Data Model](./data-model.md) - Local, per-API template describing that API's configuration, resources, and persistence model
- [Documentation Standards](./documentation-standards.md) - Technical documentation structure, formatting, and maintenance guidelines, including AI standards like this document
- [OpenSpec Tasks Mandatory Steps](./openspec-tasks-mandatory-steps.md) - Required checklist and execution rules when creating or updating OpenSpec `tasks.md` files
- [Agents Standards](./agents-standards.md) - How AI agents should operate in this repo: skills auto-loading, symlink/canonical-source integrity, OpenSpec post-apply workflow rules (root `AGENTS.md` symlinks here, not to this file)
