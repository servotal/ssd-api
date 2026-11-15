---
name: show-spec-working
description: Use when the user asks "show me X", "demo X", "walk me through X", "how X works" or requests a live feature demonstration from a spec, feature or ticket.
author: LIDR.co
version: 1.0.0
---

# show-spec-working Skill

Demonstrate a spec in a runnable way, for a **python API** (spec-first Connexion 3 service —
see `docs/api-standards.md`). The demonstration is a **live run of the API on a local server**,
calling the affected endpoints over HTTP and showing requests, responses (status + body) and
the relevant log lines — never against a non-local environment.

If the user does not provide explicit context, use the spec/change currently being worked on in
this session.

Always end by reporting completion in chat.

## Trigger phrases (high priority)

Treat these expressions as execution commands, not analysis requests:

- `show me X`
- `demo X`
- `walk me through X`
- `show X working`
- `how X works`
- `prove X works`

When any of these appear, run the demonstration workflow directly.
Do not stop at a feature summary or quick report.

## Inputs

- Optional spec context from user:
  - Direct ticket id in text (for example: `SCRUM-10`)
  - Feature name
  - Endpoint(s) / operationId(s) to demo
  - Resource ids or payloads to use
- If missing, infer from current session context and currently active work.

## Workflow

### Step 1 - Resolve target spec and scope

1. Identify the target spec/change:
   - Prefer explicit user-provided context.
   - If user text contains a ticket id pattern like `[A-Z]+-[0-9]+`, use it as primary context
     (example: `show me SCRUM-10`).
   - Otherwise, infer the spec currently being worked on.
2. Determine what the change touches:
   - **Contract**: new/changed paths, schemas, status codes, security.
   - **Behaviour**: a business rule in a service, an error mapping, a persistence effect.
   - **Runtime**: entrypoint, config, logging, health/metrics, Dockerfile.
3. List concrete scenarios to demo from the spec acceptance criteria (each as an HTTP request
   and its expected status/body), including at least one error path.

### Step 1.1 - Anti-report guardrail

Before continuing, enforce this rule:

- Never finish after only analyzing requirements.
- Never return only a quick report when the user asked to "show" or "demo".
- If execution is blocked, explicitly report the blocker and ask for exactly what is needed to
  continue the live demo.

### Step 2 - Local-server demonstration path

1. **Prepare**: `uv sync`; `CURRENT_ENV=local` (or another non-production env); required env
   vars present (secrets from env, never config); a local/disposable backing store if the API
   persists data.
2. **Start the server** in the background on a free port, production-like:
   `CURRENT_ENV=local APP_ARGS="-l INFO -s" gunicorn '<api_package>.app:main_gunicorn()' -k uvicorn.workers.UvicornWorker --bind 127.0.0.1:<port>`
   Wait for the health endpoint to answer 200 and confirm the boot log has no
   `Failed to add operation` or traceback.
3. **Walk the scenarios one at a time** with `curl -i` (or an HTTP client): show the request,
   the status code, the trimmed body, and the matching log line; confirm each against the spec.
4. **Show the error paths**: invalid input → 400 Problem Details from spec validation; missing
   resource → 404; auth/conflict paths if the change involves them.
5. **Show the persisted effect** for write operations by reading the resource back.
6. **Show the contract**: the change is visible in `<base_path>/openapi.json` and the Swagger UI
   (`<base_path>/ui/`).
7. **If the change touches the image**: build it and repeat one scenario against the container.
8. **Stop** the server/container and remove scratch data so repeated demos stay deterministic.

### Step 3 - When it can't be run locally

If a scenario depends on an external system that cannot run locally, do **not** call a shared
environment. Demonstrate it through its contract test (Starlette `TestClient(app)` with a fake adapter)
or service unit test (`pytest -k <case>`), and say explicitly why a live call was not possible.

## Safety requirements

- **Local server or in-process test client only.** Never call staging/production endpoints or
  use production credentials during a demo.
- Mask sensitive values (tokens, cookies, `Authorization` headers) in chat output.
- Keep runs idempotent — stop the server and clean up scratch data afterward.

## Completion contract

Always send a final chat message containing:

1. Target spec/change demonstrated.
2. What was executed: server command and each request.
3. Verification result per scenario (expected vs actual status/body, pass/fail).
4. Cleanup status.
5. Final handoff: "Demo complete — say the word to run another scenario or endpoint."

## Output format

```markdown
Spec demo completed for: <spec/change>

Server:
- <gunicorn command, port, CURRENT_ENV>

Scenarios:
- <METHOD path [payload]> → <status> <trimmed body> → pass/fail (<note>)

Contract:
- <new/changed operations visible in openapi.json / Swagger UI>

Cleanup:
- <server stopped, scratch data removed / failed + reason>

Next:
- Ask me to run another scenario or endpoint.
```
