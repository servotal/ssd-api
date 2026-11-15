# Data Model — TEMPLATE (per-API, local)

> **This is a starting template, not a real spec.** `docs/data-model.md` is **local to each
> API** — it MUST NOT live in `sdd-api` as a real model. Copy this file into your API's repo and
> replace every `<placeholder>` with the API's actual configuration, resources, and persistence
> model, following the same structure. For *how* to structure the code around this data, see
> [api-standards.md](./api-standards.md).

For a python API the "data model" is three things: the **configuration** it reads at boot, the
**resources** it exposes (whose wire shape is defined in the OpenAPI spec), and the
**persistence model** behind them. Document all three here; the OpenAPI document stays the
source of truth for the wire format — this file links to it rather than duplicating it.

## 1. Configuration schema (`config.<env>.{yaml,json}`)

Selected by `CURRENT_ENV`. Secrets are **referenced** by environment-variable name only.

| Key | Type | Required | Default | Notes |
|---|---|---|---|---|
| `service.host` | str | yes | `127.0.0.1` | dev server only |
| `service.port` | int | yes | `8080` | dev server only (gunicorn uses `--bind`) |
| `service.use_ssl` | bool | no | `false` | dev server only; TLS is terminated at the ingress |
| `cors.allowed_origins` | list[str] | yes | — | explicit origins per environment |
| `<section>.<key>` | `<type>` | yes/no | `<default>` | `<what it controls>` |
| `secrets.<name>` | env-var name | yes | — | value read from `$<ENV_VAR>`, never stored here |

- **Environments**: `<local / staging / pro and how they differ>`.
- **Setup (`setup.yaml`)**: runtime wiring only (`dirs.*`), separate from business config.
- **Application options**: `APP_ARGS` (`-l`, `-s`, `-q`, `-c`) when served by gunicorn.

## 2. Resources (HTTP surface)

Base path: `/<service>/v<major>.<minor>` — spec: `<api_package>/swagger/api.yaml`.

| Resource | Schema (`components/schemas`) | Operations | Notes |
|---|---|---|---|
| `<resource>` | `<ResourceName>` | `GET /<resources>`, `POST /<resources>`, `GET/PUT/DELETE /<resources>/{id}` | `<pagination, filters, idempotency>` |
| health | `Health` | `GET /health` | unauthenticated; only `{"status": "UP"\|"DOWN"}` (200/503), reuses readiness |
| management (not in spec) | — | `GET /z/health/liveness`, `GET /z/health/readiness`, `GET /z/info`, `GET /z/version`, `GET /metrics` | infrastructure only; readiness returns `components`; not routed by the public ingress |

### `<ResourceName>`

| Field | Type | Required | Constraints | Notes |
|---|---|---|---|---|
| `id` | string (uuid) | read-only | — | server-generated |
| `<field>` | `<type>` | yes/no | `<maxLength, enum, format>` | `<meaning>` |

- **Error model**: Problem Details (`application/problem+json`) for every 4xx/5xx.
- **Versioning notes**: `<fields deprecated, planned breaking changes for the next major>`.

## 3. Persistence model

| Entity / table / collection | Key | Fields | Indexes | Maps to resource |
|---|---|---|---|---|
| `<entity>` | `<pk>` | `<fields>` | `<indexes>` | `<ResourceName>` |

- **Store**: `<database / external system>`, accessed only through `<Repository>` adapters.
- **Migrations**: `<tool and location>`.
- **Invariants**: `<what must always hold — uniqueness, referential integrity, state
  transitions>`.

## 4. Operations ↔ effects

| Operation (`operationId`) | Auth | Validation beyond the spec | Persistence effect | Responses |
|---|---|---|---|---|
| `<api_package>.api.<module>.<function>` | `<scheme / public>` | `<business rule>` | `<created/updated/deleted rows, or none>` | `<200/201/400/404/409…>` |

## Open questions (resolve before/while implementing)

- `<Anything genuinely undecided — resource identity, pagination style, idempotency keys,
  consistency guarantees, auth scopes. A real open question here is more useful than none.>`
