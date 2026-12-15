---
id: EX-001
status: draft
deps: []
risk: low
model_hint: cheap
branch: be/ex-001-health-endpoint
docs_to_update:
  - docs/plan.md
needs_human:
  migration: false
  env_vars: []
  external_account: false
  write_permissions: false
  design_approval: false
  deploy: true
---

# EX-001 · Add a health endpoint to a sample app

Illustrative ticket only. It is not queued work in software-factoryX, and software-factoryX has no application to change. Copy the pattern into a project that already has an HTTP service, point it at that project's config, and set `status: ready` before an agent picks it up.

## Context

The sample service has no unauthenticated URL a process supervisor can call to see if the process is accepting requests. People currently infer that from logs. This ticket adds a small read-only endpoint that returns a fixed JSON body when the process can serve traffic.

The sample is a generic stand-in. It is not a specific product.

## Scope in

- Add `GET /health` that responds with HTTP 200, `Content-Type: application/json`, and the body `{"status":"ok"}`.
- Add one automated test that requests `/health` and checks the status code and the body.
- Add one sentence to the sample app's README naming `GET /health`.

## Scope out

- Separate liveness and readiness URLs, checks against a database or cache, and build or version metadata in the body.
- Authentication, rate limits, and new configuration.
- Any user interface.
- Deploying the service.

## Likely files

- Touch: the router or server file where other public routes are registered. Confirm the path in the sample app before editing.
- Create: a test next to the existing route tests, if that is the local pattern.
- Reuse as a pattern: an existing public GET route and its test. Do not invent a second server framework.

## Verifiable acceptance criteria

1. `GET /health` returns 200 and `{"status":"ok"}`. — The new test fails if the code or the body changes, and one local request against the sample server shows the same result.
2. The handler does not read configuration and does not open its own network connection. — Review the diff of the handler.
3. The project's full check list still passes. — Run the check commands from the project config and record the exit codes.
4. The plan doc named in `docs_to_update` has a dated line for EX-001. — The line is in the pull request diff.

## Test commands

Use the check commands in the connected project config. On a typical Node sample app, run the test script and the lint script that the config names. If the config names different commands, those win. Do not pipe the output through `head` or `tail`.

## Project rules

- Use the author, branch format, and pull-request title prefixes from the project config.
- No new dependencies.
- `needs_human.deploy` is true. Opening the pull request is the end of the agent's job.

## Risks

- The sample may already expose `/health` or `/healthz`. If it does, stop and report that instead of adding a second health URL.
- A health handler that calls a database is down whenever the database is down, so it no longer means "the process is up". This ticket must not do that.

## How the PR closes the ticket

In the pull request that implements this ticket inside the sample app, set `status` to `done` and add a dated line to `docs/plan.md` (or the plan file the project config lists) naming EX-001. Leave merge and deploy to a human. This copy stays `draft` while it lives in software-factoryX as an example.
