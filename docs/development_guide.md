# Development Guide

Shared setup instructions for any **python API** in this repo (spec-first Connexion 3 service —
see [api-standards.md](./api-standards.md)). API-specific deviations belong in that API's own
`docs/` (never edited here).

## Prerequisites

- **Python 3.12+**
- **[uv](https://docs.astral.sh/uv/)** — the only package/env manager (`pyproject.toml` +
  `uv.lock`).
- **Git**
- A **Docker-compatible engine** to build and run the image: Docker, Rancher Desktop (in
  *dockerd (moby)* mode the `docker` CLI works as-is; in *containerd* mode use `nerdctl`), or
  Podman.
- `curl` (or any HTTP client) for manual verification.

Backing services (database, broker) are the API's own and documented in its README.

## Setup

### 1. Clone and install dependencies

```bash
git clone --recurse-submodules <api-repo-url>
cd <api>
uv sync
source .venv/bin/activate
```

### 2. Environment variables

```bash
# .env (local only, never committed) — source it before running
export CURRENT_ENV=local              # REQUIRED: selects configs/config.<env>.yaml
export CONFIG_DIR=                    # optional: alternative config directory
export APP_ARGS="-l DEBUG -s"   # optional: app options when running under gunicorn
export <SERVICE>_DB_PASSWORD=...      # secrets: values here, only names in config
```

The app exits non-zero at startup if `CURRENT_ENV` (or any other required variable) is missing.

### 3. Configuration

Business config: `configs/config.<env>.{yaml,json}` (selected by `CURRENT_ENV`, overridden by
`--configfile`). Runtime wiring: `configs/setup.yaml`. Logging:
`<api_package>/configs/logging.json`. See [data-model.md](./data-model.md) and
[api-standards.md](./api-standards.md#configuration).

## Running the API

### 1. Development server

```bash
CURRENT_ENV=local python -m <api_package> -l DEBUG -s
```

Host and port come from `service.host` / `service.port` in the config. Options go directly on
the command line: `-l` level, `-s` console logs, `-q` quiet, `-c` config file.

### 2. Gunicorn (production-like)

```bash
CURRENT_ENV=local APP_ARGS="-l DEBUG -s" gunicorn '<api_package>.app:main_gunicorn()' \
  -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:9090 -w 1 --reload --timeout 900 --log-level debug
```

- The factory is quoted **with** `()`; the worker class is the uvicorn worker.
- App options go in `APP_ARGS`; anything on the gunicorn command line belongs to
  gunicorn (`--log-level` is gunicorn's own level).

### 3. Container

```bash
docker build -t <service> .
```

```bash
docker run --rm -p 9090:9090 -e APP_ARGS="-l DEBUG -s" <service>
```

```bash
docker run --rm -p 9090:9090 -v "$PWD/configs:/config:ro" -e CONFIG_DIR=/config -e CURRENT_ENV=pro <service>
```

### URLs

Everything is under the base path `/<service>/v<major>.<minor>`:

- Swagger UI: `http://localhost:<port>/<service>/v<x.y>/ui/`
- Spec: `http://localhost:<port>/<service>/v<x.y>/openapi.json`
- Health (public, only `UP`/`DOWN`): `http://localhost:<port>/<service>/v<x.y>/health`
- Liveness / readiness (infra, readiness shows components):
  `http://localhost:<port>/<service>/v<x.y>/z/health/liveness` and `.../z/health/readiness`
- Metrics (root path): `http://localhost:<port>/metrics`

## Testing

```bash
uv run ruff check .
uv run mypy .
uv run pytest                 # unit + contract tests (in-process Starlette TestClient)
uv run pytest --cov
uv run openapi-spec-validator <api_package>/swagger/api.yaml
```

Smoke test against a locally running server:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:9090/<service>/v<x.y>/health
```

## Common issues

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'app'` (gunicorn) | wrong module path | use `'<api_package>.app:main_gunicorn()'` from the project root |
| `main_gunicorn() takes 0 positional arguments but 2 were given` | factory referenced without `()` | quote it with parentheses |
| `Using worker: sync` then errors on every request | ASGI app on the sync worker | add `-k uvicorn.workers.UvicornWorker` |
| gunicorn rejects `-l DEBUG` / argparse error at boot | app options passed to gunicorn | put them in `APP_ARGS` |
| `GET /` returns 404 | everything lives under the base path | use `/<service>/v<x.y>/...` |
| `Failed to add operation for GET ...` | the handler module does not import (wrong `operationId`, wrong relative import such as `.core` instead of `..core`) | fix the import; the operation-resolution test catches it |
| `Required Environment variable not found: CURRENT_ENV!` | env var missing | export `CURRENT_ENV` |
| `Duplicated timeseries in CollectorRegistry` (tests) | metrics created inside `create_app()` | define the metric objects once at module level (or use a per-app registry) |
| `StarletteDeprecationWarning: Using httpx with starlette.testclient` | `httpx2` not installed | add `httpx2` to the dependencies |
| `-s` shows no logs on the console | file handler mistaken for a console handler | exclude `FileHandler` in the console check (see api-standards §Logging) |
| Container worker fails: `Unable to configure handler 'file_handler'` | working dir not writable by the non-root user | `chown` the workdir to the app user in the Dockerfile |
| `nerdctl build`: `buildkitd needs to be running` | Rancher Desktop in moby mode | use `docker`, or switch Rancher to containerd |
| A secret appears in `operations.log` | config/env dumped at DEBUG | stop logging config/env wholesale; rotate the secret |
