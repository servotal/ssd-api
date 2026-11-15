# Infrastructure Standards

> **Conformance language**: this document is a normative contract (deployment topology,
> operational gates). The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL
> NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be
> interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

Deployment and operational standards for **python APIs** (see
[API Standards](./api-standards.md) for the application-level architecture). A python API is
an ASGI application served by **gunicorn with the uvicorn worker** through the app factory
`'<api_package>.app:main_gunicorn()'`. Deployment is about running that server reliably per
environment, behind an ingress, with config and secrets injected, health-checked, scaled and
observed.

## Deployment shape

- **Container image** (RECOMMENDED, the default): one image per API, the same image for every
  environment, differing only by environment variables and mounted/selected config.
- **systemd service** MAY be used on plain hosts (see [systemd](#systemd-plain-hosts)); the
  server command and environment contract are identical.

Whatever the shape, these MUST hold:

- **One API per process tree**: gunicorn master + `WEB_CONCURRENCY` uvicorn workers.
- **Environment selected by `CURRENT_ENV`** (required); configs via `CONFIG_DIR` when not baked
  into the image; application options via `APP_ARGS`.
- **Non-zero exit on fatal misconfiguration** (missing `CURRENT_ENV`, unresolved config, an
  operation that fails to resolve) so the orchestrator restarts or alerts.
- **Secrets via the environment only** (see [Secrets](#secrets)).
- **TLS terminated at the ingress / reverse proxy**, not in the app.

## Container image

The Dockerfile MUST follow this pattern (reference: `Examples/hello-api/Dockerfile`):

```dockerfile
# syntax=docker/dockerfile:1
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim AS builder
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=0
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

FROM python:3.12-slim-bookworm
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 \
    CURRENT_ENV=local APP_ARGS="" WEB_CONCURRENCY=1
# /app must be writable by the app user: operations.log and setup dirs are created in the cwd
RUN groupadd --system app && useradd --system --gid app --home-dir /app app \
    && mkdir -p /app && chown app:app /app
WORKDIR /app
COPY --from=builder --chown=app:app /app/.venv /app/.venv
COPY --chown=app:app <api_package> ./<api_package>
COPY --chown=app:app configs ./configs
USER app
EXPOSE 9090
CMD ["gunicorn", "<api_package>.app:main_gunicorn()", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--bind", "0.0.0.0:9090", "--timeout", "900", "--access-logfile", "-"]
```

Rules:

- **Multi-stage**: dependencies resolved from `uv.lock` (`--frozen --no-dev`) in the builder;
  the runtime stage carries only the venv, the package and `configs/`.
- **Exec-form `CMD`** so gunicorn is PID 1 and receives `SIGTERM` directly.
- **Non-root user**; the working directory MUST be writable by that user (the rotating log file
  is created in the cwd — a root-owned `/app` makes the worker crash at boot with
  `Unable to configure handler 'file_handler'`).
- A **`.dockerignore`** MUST exclude `.venv/`, `__pycache__/`, `.git/`, `.env`, logs, tests,
  example configs and legacy folders.
- Images MUST NOT contain secrets. Real per-environment `config.<env>.*` files SHOULD be
  mounted (`CONFIG_DIR`) rather than baked in; if baked, they MUST be secret-free.
- Images are tagged with an immutable version (semver or commit SHA), never only `latest`.
- Builds run on any Docker-compatible engine (Docker, Rancher Desktop in *dockerd (moby)*
  mode, Podman). With Rancher Desktop in *containerd* mode use `nerdctl`; `nerdctl` does not
  work in moby mode (no BuildKit socket).

## Runtime: gunicorn + uvicorn worker

- Worker class MUST be `uvicorn.workers.UvicornWorker`.
- `WEB_CONCURRENCY` sets the worker count (start at `2 × CPU` for I/O-bound APIs, measure).
- `--timeout` and `--graceful-timeout` MUST be set deliberately; in-flight requests finish
  within the graceful window on `SIGTERM`.
- Access log to stdout (`--access-logfile -`); application log level via `APP_ARGS`,
  gunicorn's own via `--log-level`.
- `--reload` is for development only.

## Orchestration (Kubernetes or equivalent)

- A `Deployment` with ≥ 2 replicas in production, a `Service`, and an `Ingress` (TLS) routing
  the API's base path (`/<service>/v<major>.<minor>`).
- **Probes**: `livenessProbe` on `<base_path>/z/health/liveness` (fixed, runs no checks) and
  `readinessProbe` on `<base_path>/z/health/readiness` (the developer-defined readiness, which
  MAY include downstream dependencies); liveness MUST NOT depend on them. Probes hit the pod
  directly, not the ingress.
- **Management surface stays internal**: the Ingress MUST route only the base path
  (`/<service>/v<major>.<minor>`) and MUST NOT expose `<base_path>/z/*` or `/metrics`. They
  share the application's port, so the app does not protect them by itself; this is enforced at
  the ingress/proxy (or a network policy). The public health is `GET <base_path>/health`
  (only `UP`/`DOWN`).
- `terminationGracePeriodSeconds` ≥ gunicorn `--graceful-timeout`.
- Resource `requests`/`limits` set; horizontal scaling by replicas, vertical by
  `WEB_CONCURRENCY`.
- `securityContext`: `runAsNonRoot: true`, `readOnlyRootFilesystem` where the log path allows
  (or log only to stdout in-cluster).

## systemd (plain hosts)

```ini
# /etc/systemd/system/<service>@.service
[Unit]
Description=<Service> API (%i)
After=network-online.target

[Service]
User=<svcuser>
WorkingDirectory=/opt/<service>
Environment="CURRENT_ENV=%i"
EnvironmentFile=-/etc/<service>/%i.env
ExecStart=/opt/<service>/.venv/bin/gunicorn '<api_package>.app:main_gunicorn()' \
  -k uvicorn.workers.UvicornWorker --bind 127.0.0.1:9090 --timeout 900 --access-logfile -
KillSignal=SIGTERM
TimeoutStopSec=30
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Bind to localhost and put a reverse proxy (nginx, Caddy) in front for TLS.

## Configuration & environment selection

- `CURRENT_ENV` selects the environment everywhere; the loaded config path is logged at boot.
- Business config (`config.<env>.*`), runtime wiring (`setup.yaml`) and logging config
  (`logging.json`) ship with or are mounted next to the code; **secrets do not**.
- Per-environment differences MUST be config/env, never code branches on the environment name.

## Secrets

- **Environment variables only**, delivered by the platform's secret mechanism (Kubernetes
  `Secret` → env, systemd `EnvironmentFile` root-owned `chmod 600`, CI/CD secret store) —
  never committed, never in images, never logged.
- Secrets are per environment and MUST NOT be reused across environments.
- A committed or image-baked secret MUST be **rotated**, not merely deleted.

## Logging

- stdout/stderr are the primary sink in containers (collected by the platform). The rotating
  `operations.log` is OPTIONAL in-cluster and REQUIRED on plain hosts (with size-based rotation
  or `logrotate`).
- Logs MUST NOT contain secrets, full configs, environment dumps, or auth headers.

## Observability

- Prometheus scrapes `/metrics` (root path, outside the base path) directly on the pod, never
  through the public ingress; with multiple workers use multiprocess mode (see
  [API Standards](./api-standards.md#observability-health-and-metrics)).
- Alert on: error rate (5xx), latency percentiles, restarts, `app_readiness == 0` and
  `health_check_up == 0` per component.
- Every log line and error response SHOULD carry a request/correlation id propagated from the
  ingress.

## CI/CD

- CI MUST run `ruff`, `mypy`, `pytest` (including the operation-resolution test) and OpenAPI
  validation, then build the image. A green pipeline is the pre-merge gate.
- Deployment is an **effectful, individually-confirmed action** — an agent MUST NOT deploy
  unattended.
- Deploy to a non-production environment first, verify health and a smoke test against the
  base path, then promote the **same image** to production.
- A breaking API change ships under a new major base path, with the previous version kept
  running until clients migrate.
