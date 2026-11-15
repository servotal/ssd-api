# Python API Standards and Best Practices

> **Conformance language**: this document is a normative contract — agents generate API code
> directly from it. The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL
> NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be
> interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Table of Contents

- [Overview](#overview)
- [Technology Stack](#technology-stack)
- [Architecture Overview](#architecture-overview)
- [OpenAPI Contract (spec-first)](#openapi-contract-spec-first)
- [Application Bootstrap and Entrypoints](#application-bootstrap-and-entrypoints)
- [Request Handling](#request-handling)
- [Configuration](#configuration)
- [Logging](#logging)
- [Observability: Health and Metrics](#observability-health-and-metrics)
- [Concurrency, Statelessness and Lifecycle](#concurrency-statelessness-and-lifecycle)
- [Persistence](#persistence)
- [SOLID and DRY Principles](#solid-and-dry-principles)
- [Coding Standards](#coding-standards)
- [Error Handling](#error-handling)
- [Testing Standards](#testing-standards)
- [Packaging and Dependencies](#packaging-and-dependencies)
- [Deployment](#deployment)
- [Security Best Practices](#security-best-practices)
- [Reference implementation](#reference-implementation)

## Overview

A **python API** in this repo is an HTTP service that exposes a **REST/JSON** interface
described by an **OpenAPI 3** document. It loads configuration, initialises logging and runtime
setup once at boot, and then serves requests concurrently from one or more worker processes.
It is **not** a CLI job and **not** a frontend. The patterns here are **API-agnostic**: a CRUD
service, a façade over other systems, a metrics collector, or a query API all share the same
skeleton.

Two rules shape everything else:

1. **The OpenAPI document is the contract and the single source of truth for the HTTP
   surface.** Routing, request validation, and the interactive docs are generated from it; code
   implements what the spec declares — never the other way round.
2. **HTTP handling is separated from business logic.** Handlers are a thin translation layer
   (request → service call → response); the decision/business logic lives in framework-free
   services that are unit-testable without a server, a network, or credentials.

## Technology Stack

### Core

- **Language**: Python 3.12+.
- **Framework**: [Connexion 3](https://connexion.readthedocs.io/) (`connexion[swagger-ui,uvicorn]`)
  in **spec-first** mode over ASGI. `connexion.AsyncApp` is a Starlette-based **ASGI**
  application: there is **no Flask app** and Flask or any `flask-*` extension MUST NOT be a
  dependency. Cross-cutting concerns are **ASGI middlewares** registered on the Connexion app.
- **Servers**:
  - Production: **gunicorn** with the **uvicorn worker** (`uvicorn.workers.UvicornWorker`).
    The default gunicorn `sync` worker MUST NOT be used — it cannot run an ASGI app.
  - Development: Connexion's built-in `app.run()` (uvicorn). It MUST NOT be used in production.
- **Spec**: OpenAPI **3.0.x** YAML, stored in the package (`<api_package>/swagger/api.yaml`).
- **Cross-cutting middlewares**, registered with
  `app.add_middleware(<cls>, position=MiddlewarePosition.BEFORE_EXCEPTION, ...)` so they also see
  error responses (400/404/500) and answer CORS preflight before routing:
  `starlette.middleware.cors.CORSMiddleware` (CORS), `starlette.middleware.gzip.GZipMiddleware`
  (compression), a Prometheus middleware over `prometheus_client` (HTTP metrics and `/metrics`)
  and a management router (liveness/readiness/info/version) — see
  [Observability](#observability-health-and-metrics). **Order**: the first middleware added is
  the outermost, so register CORS, then metrics, then management, then compression.
- **Config**: YAML (preferred) or JSON, loaded per environment (see [Configuration](#configuration)),
  `PyYAML` `safe_load`. Config MUST NOT be executable Python.
- **Typing/validation**: request/response shape is validated by Connexion against the spec.
  Internal structured data (config, domain records) SHOULD be modelled with dataclasses or
  Pydantic v2. Type hints on every signature.
- **Logging**: stdlib `logging` configured via `logging.config.dictConfig` (see [Logging](#logging));
  never `print()` for operational output.

### Testing and Tooling

- **pytest** (`pytest-cov` for coverage). Starlette's `TestClient(app)`
  (`starlette.testclient`) for in-process HTTP tests; it requires the **`httpx2`** package (see
  [Packaging](#packaging-and-dependencies)). No live network in tests.
- **Linting/formatting**: `ruff`. Static typing: `mypy` (strict where practical).
- **Spec validation**: `openapi-spec-validator` (or an equivalent linter) in CI.
- **Package/env manager**: **`uv`** (`pyproject.toml` + `uv.lock`). Contributors and agents MUST
  NOT mix bare `pip`, `pipenv`, or `poetry` in the same project, and MUST NOT keep a second,
  stale manifest (`Pipfile`, `requirements.txt`) next to `pyproject.toml`.

## Architecture Overview

An API MUST be layered so that dependencies point **inward** — business logic depends on
nothing HTTP- or framework-specific, and outer layers depend on inner ones, never the reverse:

```
<project>/
├── pyproject.toml / uv.lock
├── Dockerfile / .dockerignore
├── configs/                  # per-environment business config + runtime wiring
│   ├── config.<env>.yaml
│   └── setup.yaml
└── <api_package>/
    ├── __init__.py           # __version__
    ├── __main__.py           # `python -m <api_package>` → app.main()  (dev server)
    ├── app.py                # parse_args, _init (boot), create_app(), main(), main_gunicorn()
    ├── swagger/
    │   └── api.yaml          # OpenAPI 3 contract — the HTTP surface
    ├── api/                  # HTTP handlers (operationId targets) — thin
    │   ├── health.py         # readiness() (developer-defined) + get() = GET /health
    │   └── <resource>.py
    ├── services/             # business logic — pure, framework-free, unit-testable
    ├── adapters/             # outbound I/O: repositories, HTTP clients, queues (behind Protocols)
    ├── core/                 # setupjob.py (Environment/Config/Setup/Logger), yaml_loader.py,
    │                         # management.py (liveness/readiness plumbing),
    │                         # prometheus/middleware.py (HTTP metrics + /metrics)
    └── configs/
        └── logging.json      # dictConfig
```

**Dependency rule** (MUST hold):

- `core/` depends only on the standard library, small utilities and the ASGI/metrics libraries
  (Starlette, anyio, `prometheus_client`) — never on `api/`, `services/`, or `adapters/`.
  Anything `core/` needs from the developer (e.g. the readiness function) is **passed in** by
  `create_app()`, never imported.
- `services/` MUST NOT import Connexion, Starlette, `request`, or any HTTP type, and MUST NOT
  perform I/O directly. It receives plain data and depends on adapter **interfaces**
  (`typing.Protocol`), so tests can pass fakes.
- `adapters/` implement those interfaces (database, external HTTP APIs, message brokers). They
  are the only layer that talks to the outside world.
- `api/` handlers translate HTTP ↔ service calls. They MUST NOT contain business rules and
  MUST NOT construct adapters themselves.
- **`create_app()` is the composition root**: it builds the Connexion app, attaches extensions,
  and wires adapters into services through a single, documented mechanism (an app-level
  registry, an explicit `configure()` setter on the handler module, or a DI container).
  Handlers obtain services through that mechanism only.

## OpenAPI Contract (spec-first)

### Location and loading

- The spec MUST live inside the package (`<api_package>/swagger/api.yaml`) so it ships in the
  image/wheel, and is loaded with `connexion.AsyncApp(__name__, specification_dir='swagger/')`
  (the directory MAY come from `setup.dirs.swagger`) + `app.add_api('api.yaml', ...)`.
- The Swagger UI SHOULD be enabled outside production and disabled in production, driven by
  config and passed as `swagger_ui_options=SwaggerUIOptions(swagger_ui=...)`
  (`connexion.options`). The Connexion 2 form `options={"swagger_ui": ...}` is silently ignored
  by Connexion 3 (the UI stays on) and MUST NOT be used. The UI is served under
  `<base_path>/ui/`; the raw spec under `<base_path>/openapi.json`.

### Base path and versioning

- Every API MUST be served under a versioned base path declared in `servers[].url`:
  `/<service>/v<major>.<minor>` (e.g. `/hello/v1.0`). Nothing is served at `/`, so `GET /`
  returning 404 is expected, not a bug.
- `info.version` follows semver. A **breaking change** (removed/renamed field, path or
  operation; tightened validation; changed status code semantics) REQUIRES a new major base
  path; additive changes MAY stay on the current one.
- Routers attached outside the spec (management: liveness/readiness/info/version) MUST be
  mounted under the same base path (e.g. `<base_path>/z`). The only endpoint outside the base
  path is `/metrics` (Prometheus convention). Everything not declared in the spec (`/z/*`,
  `/metrics`) is infrastructure surface: keep it out of the public ingress (see
  [Infrastructure Standards](./infrastructure-standards.md)).

### Operations

- Every operation MUST declare an explicit, fully-qualified `operationId`
  (`<api_package>.api.<module>.<function>`), a `summary`, `tags`, its parameters/request body
  with schemas, and every status code it can return. `RestyResolver('api')` MAY be configured
  as a fallback resolver, but explicit `operationId`s are REQUIRED.
- **Every declared operation MUST resolve and be implemented.** An `operationId` that does not
  import (wrong module path, broken relative import inside the handler module) makes Connexion
  log `Failed to add operation …` and serve without that route; it is a defect and tests MUST
  fail on it (see [Testing](#testing-standards)). `resolver_error` MUST NOT be configured to
  mask it.
- **No dead contract.** Declared but unused components (parameters, schemas, request bodies,
  security schemes) MUST be removed. A security scheme whose `x-*InfoFunc` points to a function
  that does not exist is a defect, even if no operation uses it yet.
- Reusable shapes go in `components/` (`schemas`, `responses`, `parameters`, `requestBodies`)
  and are referenced with `$ref`, not duplicated.
- Request and response bodies MUST have schemas; `content: {}` placeholders are only acceptable
  for genuinely bodiless responses (e.g. `204`).

### Validation

- Request validation is done by Connexion from the spec (types, required fields, formats,
  enums, `maxLength`/`maximum`). Handlers MUST NOT re-implement what the spec already enforces,
  and MUST NOT accept input the spec does not declare.
- Limits that protect the service (body size, string lengths, page sizes) MUST be expressed in
  the spec where possible; any that cannot be (e.g. raw `text/plain` bodies) MUST be enforced
  explicitly in the handler.

## Application Bootstrap and Entrypoints

### Boot sequence

`app.py` MUST centralise boot in an `_init(args)` step that composes, **in this order**
(see [rationals/setup-and-configuration.md](./rationals/setup-and-configuration.md)):

```
Environment → Config → Setup → Logger → create_app() → add_api()
 (fail fast)  (per env)  (dirs)  (logging)  (middlewares)  (routes from spec)
```

### Entrypoints — two, and only two

| Entrypoint | Use | Contract |
|---|---|---|
| `python -m <api_package>` → `app.main()` | local development | parses `sys.argv`, boots, `create_app()`, `add_api()`, then `app.run(host, port)` from `config.service` |
| `gunicorn '<api_package>.app:main_gunicorn()' -k uvicorn.workers.UvicornWorker` | production / containers | **app factory**: boots, builds and **returns** the app; MUST NOT call `app.run()` |

Rules for the factory:

- `main_gunicorn()` MUST `return app`. It is referenced **with parentheses and quoted**
  (`'pkg.app:main_gunicorn()'`), so gunicorn calls it once at startup. Referencing it without
  `()` makes gunicorn treat the function as the WSGI callable (`takes 0 positional arguments
  but 2 were given`).
- Under gunicorn, `sys.argv` holds **gunicorn's** flags. The factory MUST NOT parse
  `sys.argv`; application options (log level, console stream, config file) come from a single
  environment variable `APP_ARGS` (e.g. `APP_ARGS="-l DEBUG -s"`), parsed with
  `shlex.split` through the same `parse_args(argv)` used by `main()`. `parse_args` therefore
  MUST accept an explicit `argv`.
- Application log level (`-l` via `APP_ARGS`) and gunicorn's own log level
  (`--log-level`) are independent and MUST be documented as such.

### CLI options (shared by both entrypoints)

`-V/--version`, `-c/--configfile`, `-l/--loglevel` (default `ERROR`), `-s/--stream`,
`-q/--quiet` (mutually exclusive with `-s`). **Every declared option MUST be honoured** — a
parsed-but-dead option is a defect. Do not keep CLI scaffolding (subcommands, `--dry-run`,
`--status`) inherited from job templates unless the API really implements it.

## Request Handling

- A handler is a module-level function named by its `operationId`. It receives the validated
  parameters as keyword arguments (and `body` for request bodies), calls a service, and returns
  `(body, status)` or `(body, status, headers)`. JSON is the default representation.
- When an operation declares more than one response media type (typically `application/json`
  for success and `application/problem+json` for errors) and response validation is on,
  Connexion cannot infer which one the handler returned and answers 500
  (`NonConformingResponseHeaders`). Handlers MUST then set `Content-Type` explicitly — e.g. a
  shared `ok(body)` helper returning `(body, 200, {"Content-Type": "application/json"})`.
- Handlers MUST be **thin**: no business rules, no SQL, no outbound HTTP. If a handler grows
  beyond parameter mapping + one service call + response mapping, the logic belongs in
  `services/`.
- Status codes MUST match the spec: `200` read, `201` + `Location` create, `204` no content,
  `400` invalid input, `401`/`403` auth, `404` missing resource, `409` conflict, `422`
  semantically invalid, `5xx` only for server faults.
- Collections SHOULD be paginated (`limit`/`offset` or cursor) with a spec-enforced maximum
  page size.
- Write operations that a client may retry (`POST` creating resources, payments, messages)
  SHOULD support idempotency (natural keys or an `Idempotency-Key` header).
- Handlers MUST NOT keep request data in module-level/global variables.

## Configuration

> See [rationals/setup-and-configuration.md](./rationals/setup-and-configuration.md) for the
> full boot pattern and its rationale.

- **Environment selection**: `CURRENT_ENV` (e.g. `local`, `staging`, `pro`) selects
  `config.<env>.{yaml,json}`. It is a **required** variable: the app MUST refuse to start
  (non-zero exit) if it is missing. The same image runs every environment.
- **Sources, in precedence order** (highest wins): `-c/--configfile` → `CURRENT_ENV` file in
  the discovered config dir. The loaded file MUST be logged at startup (path only, not
  contents).
- **Config search dirs** (first hit wins): `$CONFIG_DIR` → `<project_root>/configs` →
  `<cwd>/configs` → `<package_root>/configs`. Both `.yaml/.yml` and `.json` accepted, by
  extension. `CONFIG_DIR` lets a container mount configs without rebuilding the image.
- **Config file MUST be a top-level mapping**; non-mapping roots are rejected with a clear
  error.
- **Service section**: `service.host`, `service.port`, `service.use_ssl` configure the dev
  server only; under gunicorn the bind address comes from gunicorn's `--bind`.
- **Setup vs config**: runtime wiring (directories) lives in `setup.yaml` → `Setup`; business
  parameters in `config.<env>.*`.
- **Secrets MUST NOT live in config files** — see [Security](#security-best-practices).
- Configuration is read **once at boot** and treated as immutable while serving.

## Logging

- Logging MUST be configured centrally via `logging.config.dictConfig` from the committed
  `<api_package>/configs/logging.json` (overridable with `--logconfigfile`).
- MUST support: a **rotating file handler** (`operations.log`, relative paths resolved against
  the working directory), an optional **console stream** (`-s`), `-q` to disable output, and
  `-l` for the level.
- The console-stream check MUST NOT treat a `FileHandler` as a console: `FileHandler`
  subclasses `StreamHandler`, so the test is `isinstance(h, StreamHandler) and not
  isinstance(h, FileHandler)`.
- Under gunicorn, access logs go to stdout (`--access-logfile -`) so the container runtime
  collects them.
- Log one line per significant business action at INFO with enough context to reconstruct it
  (resource id, operation, outcome); diagnostics at DEBUG; `%`-style lazy formatting.
- Logs MUST NOT contain secrets. In particular, the loaded configuration, environment
  variables, request headers (`Authorization`, cookies) and bodies MUST NOT be dumped
  wholesale, at any level.

## Observability: Health and Metrics

### Health — liveness fixed, readiness defined by the developer

| Endpoint | Defined by | In the spec | Response |
|---|---|---|---|
| `<base_path>/z/health/liveness` | `core/management.py` (fixed) | no | always `200 {"status": "UP"}` |
| `<base_path>/z/health/readiness` | the developer, in `api/health.py` | no | `{"status", "components"}`, `200` UP / `503` DOWN |
| `<base_path>/health` | the developer, in `api/health.py` | **yes** | only `{"status": "UP"\|"DOWN"}`, `200` / `503` |

- **Liveness** answers "the process responds". It MUST NOT run checks or touch dependencies: a
  failing dependency must not make the orchestrator restart a healthy process.
- **Readiness** is the developer's decision of *when the service can take traffic*. The
  developer defines it in one place, `api/health.py`: an `async def readiness()` returning
  `{"status": "UP"|"DOWN", "components": {"<name>": {"status": "UP"|"DOWN"}, ...}}`. A helper
  (`run_checks({name: callable})`) MAY build that dict by running sync or async checks
  concurrently, each with its own timeout (an exception or a timeout counts as `DOWN`).
- `core/management.py` MUST NOT import `api/`: `create_app()` passes the function in
  (`Management(readiness=...)`). `core/` only exposes the result, applies a **global timeout**
  (a timeout or an exception is `DOWN`) and records the gauges below.
- **`GET <base_path>/health`** is a normal spec operation (`operationId` →
  `<api_package>.api.health.get`) that reuses `readiness()` and **drops `components`**, so the
  public surface reveals no dependency names. Its `200` and `503` responses MUST be declared
  with a schema (`status` enum `UP`/`DOWN`). The one readiness function feeds the probe, the
  public endpoint and the metrics, so they cannot disagree.
- Because `/health` is unauthenticated and reuses readiness, readiness checks MUST be **cheap
  and bounded** (timeouts). An expensive dependency check SHOULD be cached for a few seconds
  inside `readiness()`.
- `/z/*` is not in the OpenAPI document. It shares the application's port, so it is **not**
  private by itself: restricting it (and `/metrics`) to internal traffic is an infrastructure
  concern (see [Infrastructure Standards](./infrastructure-standards.md)).

### Metrics

- Prometheus metrics come from an **ASGI middleware** over `prometheus_client` that also serves
  `GET /metrics` (root path, outside the base path). Working at the ASGI layer it sees every
  response, including routing 404s, validation 400s and CORS preflight.
- Required metrics (names are `snake_case` with units as suffix):

  | Metric | Meaning |
  |---|---|
  | `http_requests_total{method,path,status}` | requests |
  | `http_request_duration_seconds{method,path}` | latency histogram |
  | `app_info{version}` | application version |
  | `app_liveness` | `1` while the process answers |
  | `app_readiness` | `1` if `readiness()` is `UP`, else `0` |
  | `health_check_up{check}` | `1`/`0` per component returned by `readiness()` |

- **Cardinality**: the `path` label MUST NOT carry arbitrary URLs. Responses that did not match
  a route (`404`) are recorded under a single `path="unmatched"` value.
- The liveness/readiness gauges are refreshed **right before each scrape** (a `before_scrape`
  hook on the middleware), so Prometheus always sees the current state.
- Metric objects MUST be defined **once at module import**, never inside `create_app()`:
  registering the same name twice in the default registry raises, and tests build the app many
  times. (A per-app `CollectorRegistry` is an acceptable alternative.)
- With **more than one gunicorn worker**, per-process metric registries diverge; multi-worker
  deployments MUST use `prometheus_client` multiprocess mode (`PROMETHEUS_MULTIPROC_DIR`) or
  scrape each worker deliberately.
- Example/test metric generators MUST NOT ship enabled in production.

## Concurrency, Statelessness and Lifecycle

- The API runs as **N worker processes** (`WEB_CONCURRENCY`, read natively by gunicorn). Each
  worker boots independently, so boot MUST be side-effect-safe when run N times.
- The service MUST be **stateless** between requests: no in-process mutable state as a source
  of truth (sessions, counters, queues). Shared state lives in a backing store via an adapter.
  Per-process caches are allowed only if losing or diverging them is harmless.
- **Graceful shutdown**: on `SIGTERM` gunicorn stops accepting connections and lets in-flight
  requests finish within `--graceful-timeout`; handlers MUST NOT install their own signal
  handlers. Long-running work does not belong in a request — hand it to a job/queue.
- Timeouts: `--timeout` MUST be set deliberately; outbound calls from adapters MUST have
  explicit timeouts.

## Persistence

- Persistence is accessed only through **repository adapters** behind `Protocol` interfaces,
  injected into services from the composition root.
- Each request uses its own unit of work / connection from a pool; connections MUST NOT be
  shared across requests without a pool.
- Schema changes are versioned migrations committed with the code; the persisted model is
  documented in the API's local `docs/data-model.md`.
- A failed write MUST leave persisted data unchanged (transaction or compensation) and map to
  the appropriate error response.

## SOLID and DRY Principles

- **Single Responsibility**: the spec declares, the handler translates, the service decides,
  the adapter talks to the outside world, `core/` wires config/log/setup.
- **Open/Closed**: a new resource is a new spec path + a new handler module + a new service,
  not a branch inside an existing handler.
- **Dependency Inversion**: services depend on adapter `Protocol`s so fakes drive them in tests.
- **DRY**: cross-cutting concerns (pagination, error mapping, auth checks, metrics helpers) live
  once, in shared modules or spec `components/`, not copy-pasted per handler.

## Coding Standards

- PEP 8 naming: `snake_case` functions/modules, `PascalCase` classes, `UPPER_SNAKE_CASE`
  constants. Handler names match their `operationId` and read as verbs (`get_item`,
  `create_item`, `list_items`).
- Every function signature MUST be fully typed. Services MUST NOT use `Any` except at explicit
  boundary-parsing points.
- Relative imports inside the package MUST be correct for the module's depth (`from ..core
  import x` from `api/`); a wrong relative import is only discovered when Connexion resolves the
  operation, which is why operation resolution is tested.
- No debug `print()` calls, no commented-out code blocks left in `app.py` or handlers.

## Error Handling

- Errors are returned as **Problem Details** (RFC 7807, `application/problem+json`) — the
  format Connexion uses for its own validation errors — with `status`, `title`, and a
  non-sensitive `detail`.
- Distinguish **expected conditions** (not found, conflict, invalid state) — mapped to 4xx by
  the handler or a shared error mapper — from **defects** (unexpected exceptions), which return
  a generic 500 and are logged with `exc_info=True`.
- Responses MUST NOT leak stack traces, SQL, internal paths, or configuration.
- Adapter failures MUST degrade the affected request only (e.g. 502/503/504 with a clear
  problem), never take down the worker; code MUST NOT swallow exceptions silently.

## Testing Standards

- **Service unit tests**: pure business logic with fake adapters; no HTTP, no network, no
  credentials. These are the bulk of coverage.
- **Contract / HTTP tests**: build the app in-process with `create_app()` + `add_api()` and
  call it through Starlette's `TestClient(app)`; assert status codes, response bodies against
  the spec, and Problem Details for invalid input.
- **Operation-resolution test (REQUIRED)**: a test that builds the app with `create_app()` +
  `add_api()` and sends one request through `TestClient(app)` (Connexion builds its routing
  lazily on the first request). With Connexion's default settings an unresolvable
  `operationId` raises `ResolverError` there, failing the test; the running server would only
  log `Failed to add operation` and keep serving without that route. The app MUST NOT set
  `resolver_error` (e.g. `501`), which turns the defect into a silent 501.
- **Test fixtures**: the app SHOULD be built once per test session. If tests build it more
  than once per process, `create_app()` MUST NOT register metrics in prometheus' global
  `REGISTRY` (a second registration raises `Duplicated timeseries`): define the metric objects
  once at module import, or pass a per-app `CollectorRegistry`.
- **Health tests (REQUIRED)**: liveness stays `200` while readiness is `DOWN`; readiness shows
  `components` and returns `503` when `DOWN`; `GET <base_path>/health` returns only `status`
  (no `components`) with `200`/`503`; a readiness function that raises or times out is `DOWN`.
  Tests swap the developer's `readiness()` for a fake (e.g. `mock.patch.object`).
- **Startup test (REQUIRED)**: boot through the real `_init` (no stubbed setup) in a temporary
  working directory and assert that `APP_ARGS` (`-l`, `-s`) reaches the logger and that
  `operations.log` is written in the cwd.
- **Version consistency**: `pyproject.toml`, the package `__version__` and the spec's
  `info.version` MUST agree; a test fails if they diverge.
- **Spec validation**: the OpenAPI document MUST validate in CI.
- **AAA** structure; behavioural names: `test_<unit>_<condition>_<expected>`.
- A green suite is a completion gate; a failing test surfaces a defect, it is not to be relaxed.

## Packaging and Dependencies

- Dependencies are declared in `pyproject.toml` and locked in `uv.lock`; install with
  `uv sync`, images with `uv sync --frozen --no-dev`.
- Only real dependencies are declared: no unused framework extras (no `flask`, no `flask-*`),
  no private wheels that the code no longer imports.
- Declare **`httpx2`** as a dependency: Connexion imports `starlette.testclient` when it loads,
  and Starlette prefers `httpx2` (it falls back to `httpx` with a deprecation warning). It is
  needed at runtime, not only in tests.
- The API MUST be runnable from a clean checkout after `uv sync` with both entrypoints in
  [Application Bootstrap](#application-bootstrap-and-entrypoints).

## Deployment

Deployment specifics live in [Infrastructure Standards](./infrastructure-standards.md). The
application-level contract that doc relies on:

- The container entrypoint is gunicorn + uvicorn worker calling the app factory, one service
  per container, environment selected by `CURRENT_ENV`, worker count by `WEB_CONCURRENCY`,
  application options by `APP_ARGS`, secrets via environment.
- The process MUST exit non-zero on fatal misconfiguration (missing required env var,
  unresolved config, unresolvable operation) so the orchestrator restarts or alerts.

## Security Best Practices

- **Secrets via environment/secret manager only.** Tokens, passwords, and keys MUST NOT be
  committed in `config.<env>.*`, examples, or images, and MUST NOT be logged. Config holds at
  most the *name* of the variable. A committed secret MUST be rotated, not just deleted.
- **Authentication/authorization** is declared in the spec (`securitySchemes` + `security`)
  with resolvable `x-*InfoFunc` callbacks; every non-public operation MUST be covered.
- **CORS** MUST list the allowed origins explicitly per environment; a wildcard is acceptable
  only for genuinely public, credential-less APIs.
- **Management surface** (`/z/*`, `/metrics`) exposes dependency names and internals. It MUST
  NOT be routed through the public ingress; the public health is `GET <base_path>/health`,
  which returns only `UP`/`DOWN`.
- **Diagnostic endpoints** (environment dump, log-level test, sample metrics) MUST NOT be
  reachable in production — remove them or gate them behind auth and a config switch. An
  endpoint that returns `os.environ` leaks every secret the process has.
- Input is validated by the spec; size limits are enforced (see [Validation](#validation)).
- TLS is terminated at the ingress/reverse proxy; the app trusts forwarded headers only from
  that proxy.
- The container runs as a non-root user with a read-only code tree.

## Reference implementation

`Examples/hello-api` is the reference implementation of the **previous revision** of this
standard (Connexion over Flask, `flask-*` extensions, `HELLO_ARGS`). It is **pending
alignment** with the sections above (`AsyncApp`, ASGI middlewares, health/metrics model,
`APP_ARGS`) and MUST NOT be copied for those aspects until it is updated. Its other parts
(layering, thin handlers, framework-free services with ports, typed settings, multi-stage `uv`
Dockerfile) remain valid.

`Examples/helloWorld_api` is the ASGI-native skeleton these changes were derived from: Connexion
`AsyncApp`, no Flask, middlewares for CORS/compression/metrics/management, liveness fixed and
readiness defined in `api/health.py`, `GET /health` in the spec, `APP_ARGS`, and tests for
health, middlewares, startup and version consistency. It has no business logic, so it has no
`services/` or `adapters/` layer. Known deviations that MUST NOT be copied: CORS with a
wildcard origin, the loaded configuration logged at DEBUG in `_init`, and Swagger UI passed
through the Connexion 2 `options={"swagger_ui": ...}` form instead of `swagger_ui_options`.
