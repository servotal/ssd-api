---
description: Enforce mandatory steps from openspec/config.yaml when creating tasks.md artifacts and ensure the agent executes all manual verification for python APIs
alwaysApply: true
---

# OpenSpec Tasks: Mandatory Steps Enforcement

> **Conformance language**: this document is a normative contract enforced on every OpenSpec
> `tasks.md` artifact. The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**,
> **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to
> be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

These steps target **python APIs** (spec-first Connexion 3 services — see
[api-standards.md](./api-standards.md)). Verification for an API is: the **OpenAPI contract
validates and every operation resolves**, unit and contract tests pass, and the agent **runs
the server locally and exercises the affected endpoints over HTTP**. When creating or updating
`tasks.md` artifacts in OpenSpec changes, you MUST:

## 1. Read openspec/config.yaml First

**BEFORE** creating or updating any `tasks.md` file, you MUST read `openspec/config.yaml` to
understand:
- API-specific mandatory steps
- Branch naming conventions
- Task structure requirements
- Testing and documentation requirements

## 2. Mandatory Steps

All implementation tasks MUST include these steps in the correct order:

### Step 0: Create Feature Branch (MUST BE FIRST)
- **Location**: MUST be the very first step (Step 0)
- **Branch naming**: `feature/[ticket-id]` or `feature/[change-name]`
- **Action**: Create and switch to the feature branch before any code changes

### Contract first
- If the change touches the HTTP surface, the **OpenAPI spec update is the first
  implementation step** (after Step 0), before tests and code: paths, `operationId`s, schemas,
  status codes, security. Breaking changes require a new major base path.

### Mandatory Steps (MUST Be Included):
- **Step N**: Review and Update Existing Tests (MANDATORY)
- **Step N+1**: Run Tests, Validate the Spec and Verify Operation Resolution (MANDATORY) — **AGENT MUST EXECUTE**
- **Step N+2**: Manual API Run — Local Server + HTTP Calls (MANDATORY) — **AGENT MUST EXECUTE**
- **Step N+3**: Update Technical Documentation (MANDATORY)

## 3. Manual Verification Requirements — CRITICAL: Agent Must Execute

**IMPORTANT**: The coding agent (AI) MUST perform all verification itself and MUST NOT delegate
it to the user. **Verification runs only against a locally started server (or an in-process
test client) with a non-production `CURRENT_ENV` — the agent MUST NOT call staging/production
endpoints or use production credentials, and MUST NOT write to shared data stores.**

### Step N+1: Run Tests, Validate the Spec and Verify Operation Resolution (MANDATORY)

**Implementation Steps** (Agent MUST perform):
1. **Prepare**: dependencies installed with `uv sync`; document the exact commands.
2. **Validate the contract**: run the OpenAPI validator on `<api_package>/swagger/api.yaml`.
3. **Run targeted tests first**: service unit tests and contract tests for the changed
   operations.
4. **Run the full suite**: including the operation-resolution test (no
   `Failed to add operation`). Record counts, failures, runtime, flaky behaviour.
5. **Static checks**: `ruff check .` and `mypy .`.
6. **Create the report** in `specs/<change-name>/reports/`, filename
   `YYYY-MM-DD-step-N+1-tests-and-contract-verification.md`.
7. **Mark the task completed** only after everything passes (or documented exceptions) and the
   report exists.

**Report Template**:
```markdown
# Step N+1 Report — Tests and Contract Verification

- Date: YYYY-MM-DD
- Change: <change-name>
- Agent: <agent-name>

## Commands Executed
- `<command 1>`

## Contract
- Spec validation: pass/fail
- Operations declared / resolved: X / X
- Breaking change: yes/no (base path: /<service>/v<x.y>)

## Test Results
- Targeted: X passed, Y failed, Z skipped
- Full suite: X passed, Y failed, Z skipped
- ruff / mypy: pass/fail
- Notes: <flaky tests, exceptions>
```

### Step N+2: Manual API Run — Local Server + HTTP Calls (MANDATORY)

**Implementation Steps** (Agent MUST perform):
1. **Start the server locally** in the background, production-like:
   `CURRENT_ENV=local APP_ARGS="-l DEBUG -s" gunicorn '<api_package>.app:main_gunicorn()' -k uvicorn.workers.UvicornWorker --bind 127.0.0.1:<free-port>`
   and wait until the health endpoint answers. Confirm the boot log shows no
   `Failed to add operation` and no traceback.
2. **Exercise every affected operation with curl** (or an HTTP client):
   - happy path: expected status code and body shape;
   - invalid input: `400` Problem Details from spec validation;
   - not found / conflict / auth paths the change involves;
   - for write operations, read back the resource to confirm the persisted effect, against a
     local/disposable store only.
3. **Check the shared surface**: health returns 200, Swagger UI (`<base_path>/ui/`) and
   `<base_path>/openapi.json` load and show the change.
4. **If the Dockerfile, dependencies or entrypoint changed**: build the image and repeat a
   smoke test against the container.
5. **Check the logs**: the request lines are present and contain no secrets, config dumps, or
   auth headers.
6. **Stop the server/container** and remove any scratch data.
7. **Document** commands, request/response excerpts (status + trimmed body), and log excerpts
   in `specs/<change-name>/reports/YYYY-MM-DD-step-N+2-manual-api-run.md`.
8. **Mark the task completed** only after the run behaves as specified.

## 4. Verification Checklist

Before finalizing any `tasks.md` file, verify:
- [ ] Step 0 (Create Feature Branch) is the FIRST step
- [ ] If the HTTP surface changes, the OpenAPI update comes right after Step 0
- [ ] All mandatory steps from config.yaml are included, numbered sequentially, labelled "(MANDATORY)"
- [ ] Branch naming follows `feature/[name]`
- [ ] Step N+1 includes spec validation, the operation-resolution check, and the report path
- [ ] Step N+2 explicitly says "AGENT MUST EXECUTE", runs a local server only, and lists the endpoints/status codes to check
- [ ] Docs step names the files to update (spec, data-model.md, README, *-standards.md if the pattern is general)

## 5. When This Applies

- Creating `tasks.md` via `/opsx:propose` or the `openspec-propose` skill
- Updating existing `tasks.md` files
- Any change to the API's code, contract, configuration, or image
- Implementing tasks via `/opsx:apply` or the `openspec-apply-change` skill — the agent MUST
  execute the verification

## 6. Example Structure

```markdown
## 0. Setup: Create Feature Branch (MANDATORY - FIRST STEP)
- [ ] 0.1 Create feature branch `feature/add-items-resource` from main/master
- [ ] 0.2 Verify branch creation and current branch status

## 1. Contract: OpenAPI
- [ ] 1.1 Add `/items` and `/items/{id}` paths with explicit operationIds
- [ ] 1.2 Add `Item` schema and Problem responses in components
- [ ] 1.3 Validate the spec

## 2. Service: Tests first (TDD)
...

## 3. Handlers and wiring
...

## 8. Review and Update Existing Tests (MANDATORY)
...

## 9. Run Tests, Validate the Spec and Verify Operation Resolution (MANDATORY - AGENT MUST EXECUTE)
- [ ] 9.1 Validate `swagger/api.yaml`
- [ ] 9.2 Run targeted service + contract tests
- [ ] 9.3 Run the full suite incl. the operation-resolution test; ruff; mypy
- [ ] 9.4 Create report `specs/<change-name>/reports/YYYY-MM-DD-step-N+1-tests-and-contract-verification.md`

## 10. Manual API Run — Local Server + HTTP Calls (MANDATORY - AGENT MUST EXECUTE)
- [ ] 10.1 Start gunicorn + uvicorn worker locally with CURRENT_ENV=local; wait for health 200
- [ ] 10.2 curl GET /items → 200; POST /items → 201 + Location; invalid body → 400 problem
- [ ] 10.3 GET /items/{missing} → 404 problem
- [ ] 10.4 Swagger UI and openapi.json show the new paths
- [ ] 10.5 Logs contain no secrets; stop the server
- [ ] 10.6 Create report `specs/<change-name>/reports/YYYY-MM-DD-step-N+2-manual-api-run.md`

## 11. Update Technical Documentation (MANDATORY)
...
```

## 7. Agent Execution Requirements

**CRITICAL**: when implementing tasks (`openspec-apply-change` / `/opsx:apply`), the agent MUST:

1. **Execute all verification itself**: install, validate the spec, run the tests, start the
   server locally, call the endpoints, stop the server.
2. **Mark tasks completed only after** the results were verified and documented.
3. **Never delegate verification** to the user, never mark unexecuted steps as done, never call
   non-local environments or use production credentials.
4. **Document execution**: commands, request/response excerpts, log excerpts, issues and
   resolutions.

## Failure to Follow

If you create tasks without these mandatory steps, the user will need to manually fix
`tasks.md`. Always read `openspec/config.yaml` first and include all mandatory steps.

**If you implement tasks without running the tests and the local API verification yourself,
you are violating this rule.**
