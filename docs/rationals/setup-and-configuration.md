# Rational — Setup & Configuration strategy for a python API

API-agnostic guidance on how a python API resolves and loads its configuration, runtime
wiring, logging and secrets at boot, and how that boot is shared by its two entrypoints. This
is the **pattern**; each API documents its concrete instance locally (in its own
`docs/rationals/`). It expands on [api-standards.md](../api-standards.md) §Application Bootstrap,
§Configuration and §Security — read those first for the normative rules; this doc explains the
*how and why*.

> **Inherited vs local.** This rational is generic and lives in `sdd-api` (shared). An API's
> concrete config doc — real variable names, file names, domain config blocks — is **local**
> to that API and MUST NOT be added here.

---

## 1. The bootstrap pieces

`app.py` centralises boot in `_init(args)`, called by both entrypoints, composing four concerns
**in dependency order**, then building the app:

| # | Piece | Reads | Produces |
|---|---|---|---|
| 1 | **Environment** | `os.environ` | validates required vars (`CURRENT_ENV`); exits non-zero if missing |
| 2 | **Config** | `config.<env>.{yaml,json}` or `--configfile` | the business `config` mapping |
| 3 | **Setup** | `setup.yaml` | nested runtime wiring (`setup.dirs.*`) |
| 4 | **Logger** | `logging.json` (dictConfig) + `-l/-s/-q` | the configured logger |
| 5 | **create_app** | config, setup | Connexion `AsyncApp` + ASGI middlewares (CORS, compression, metrics, management router) |
| 6 | **add_api** | `swagger/api.yaml` | routes + validation from the spec |

```
Environment → Config → Setup → Logger → create_app() → add_api() → serve
 (fail fast)  (per env)  (dirs)  (logging)  (middlewares)  (contract)
```

Rationale: fail fast on a broken environment before doing any work; load *what* (config)
before *where* (setup) before *how to report* (logging); attach the contract last so a broken
operation is reported through the configured logger.

---

## 2. Two entrypoints, one boot

| | `python -m <api_package>` | `gunicorn '<api_package>.app:main_gunicorn()'` |
|---|---|---|
| Function | `main()` | `main_gunicorn()` (factory) |
| Options from | `sys.argv` | `$APP_ARGS` (`shlex.split`) |
| Serves with | `app.run(host, port)` from `config.service` | gunicorn `--bind`, uvicorn workers |
| Returns | never (blocks) | the app object |

Why the factory reads options from an environment variable: gunicorn imports the module and
calls the factory inside a process whose `sys.argv` contains gunicorn's own flags
(`--bind`, `-w`, `-k` …). Parsing `sys.argv` there makes argparse fail on unknown arguments. A
dedicated variable keeps the same option set (`-l`, `-s`, `-q`, `-c`) for both entrypoints
without colliding with the server's CLI. `parse_args(argv)` takes an explicit list for exactly
this reason.

Why a factory and not a module-level `app = ...`: importing the module stays side-effect free
(tests and tools can import it without booting), and boot happens once per worker at the moment
gunicorn asks for the app.

---

## 3. Business config — `config.<env>.{yaml,json}`

- **Environment selection**: `CURRENT_ENV` (required). The same image runs every environment.
- **Explicit override**: `--configfile <path>` wins, loaded by extension.
- **Search order** (first hit wins), so the API runs from a checkout, a container, or a mounted
  volume without code changes:

  | # | Candidate dir | Note |
  |---|---|---|
  | 1 | `$CONFIG_DIR` | explicit override — e.g. a read-only volume in a container |
  | 2 | `<project_root>/configs` | the usual one |
  | 3 | `<cwd>/configs` | current working dir |
  | 4 | `<package_root>/configs` | packaged fallback |

- **Shape**: a top-level mapping; reject anything else. Record `config_path`/`config_dir` for
  diagnostics and log the **path** at boot — never the contents.
- **Immutable while serving**: config is read once per worker at boot.

---

## 4. Runtime setup — `setup.yaml`

Runtime wiring (directories) separate from business config, loaded into a nested object
(`setup.dirs.<x>`). The YAML loader MAY support `${NAME:default}` interpolation from the
environment, the same file, or the business config; keep it modest and declarative.

---

## 5. Logging — `logging.json`

Central `dictConfig`, refined by CLI flags (level default `ERROR`, console stream, quiet).
Rotating file handler for `operations.log` (relative to the cwd — which therefore MUST be
writable, also in containers). The console check MUST exclude `FileHandler`, which subclasses
`StreamHandler`. Never log secrets, config contents, or environment dumps.

---

## 6. Secrets — environment only

Secrets come from environment variables delivered per environment (sourced `.env` locally, the
platform's secret mechanism in deployment). Config holds at most the variable *name*. Real
per-env config files and `.env*` are git-ignored and not baked into images. A committed secret
is **rotated**, not just deleted.

---

## 7. Precedence, end to end

1. `--configfile <path>` (via argv or `APP_ARGS`) — the whole business config.
2. `CURRENT_ENV` → `config.<env>.*` — via the candidate-dir search (`CONFIG_DIR` first).
3. CLI options — orthogonal behaviour (log level, stream, quiet).
4. Server options (gunicorn flags, `WEB_CONCURRENCY`) — bind address, workers, timeouts.

---

## 8. Checklist for a new API

- [ ] `_init` composes Environment → Config → Setup → Logger; `create_app()` then `add_api()`.
- [ ] `parse_args(argv=None)`; `main()` uses `sys.argv`, `main_gunicorn()` uses `APP_ARGS` and returns the app.
- [ ] `CURRENT_ENV` required; `CONFIG_DIR` honoured; loaded path logged, contents not.
- [ ] `setup.yaml` holds only runtime dirs.
- [ ] Logging via `dictConfig` + `-l/-s/-q`; console check excludes `FileHandler`; no secrets.
- [ ] Secrets from env only; `.env*` and real configs git-ignored and kept out of the image.
- [ ] The API's **concrete** config doc lives in that API's local `docs/rationals/`.
