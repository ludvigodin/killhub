# Killhub — Product review and fixes

Review date: 2026-11-27. Reviewed commit: `71dcf70`.
Repository: `/Users/ludvigodinhestvik/git/killhub`.

## Current assessment

The earlier checklist is substantially implemented. Discovery and repair now call Vultr Inference through `EnvironmentAgent`; the executor supports services, command environments, supervision, and additional probe types. Worker exception cleanup, advisory grouping, canary attempt classification, and host cleanup acceptance checks have regression coverage.

Five reproducible defects remain below. They concern cancellation ownership, integration between the planner and executable profile contract, inference accounting, and duplicate launches. Passing unit tests do not currently cover these combinations.

This review used source inspection, automated checks, temporary local ledgers, and simulated inference/sandbox results. It did not submit cloud jobs, execute submitted repository code on the host, or independently validate production sandbox behavior.

## Findings

### 1. P1 — Cancellation can be overwritten by an in-flight finalizer

Code: `explore/finalize.py:239`, `explore/finalize.py:342`, `explore/finalize.py:370`, `explore/service.py:414`, `explore/ledger/store.py:538`.

The worker evaluates outcome gates before teardown and retains that terminal decision. Cancellation can complete while teardown is running. The worker then resumes with finalizer write privileges, replaces the cancellation receipt, publishes its earlier terminal decision, and releases admission capacity again.

**Controlled reproduction:** a readiness-passed job entered finalization. During simulated teardown, the real cancellation service completed with simulated successful removal. Its response was `cancelled`. Resuming the worker produced:

```json
{"cancel_response_status":"cancelled","final_status":"completed","cancel_requested":true,"receipt_outcome":"completed","terminal_events":["cancelled","completed"],"admission_release_calls":2}
```

**Required fix:** make terminal ownership and receipt/status publication atomic with respect to cancellation. Once cancellation owns the outcome, another finalizer must not overwrite it. Release admission capacity exactly once per job.

**Acceptance:** cancel after gate evaluation, during teardown, and immediately before terminal commit. Every interleaving retains a cancellation-consistent receipt and terminal stream, with one admission release.

### 2. P1 — The planner rejects every proposed backing service

Code: `explore/plan_llm.py:383`, `explore/plan_llm.py:579`, `explore/profile.py:533`.

`_clean_services` reconstructs each service without its `healthcheck`. The executable profile validator requires that field. Every nonempty model-proposed service list therefore fails validation, even when the original proposal was valid. Service environment and supervision settings are also dropped.

**Controlled reproduction:** a webapp profile with a complete backing-service declaration passed `validate_profile`. Passing the same input through `sanitize_profile` raised:

```text
plan_profile_invalid: services[0].healthcheck is required
```

Discovery or repair then falls back to its earlier plan. The executor can run services, but the planner cannot deliver a valid service declaration to it.

**Required fix:** preserve and validate the supported service health checks, environment, supervision, stop signal, and restart limit. Align proposal sanitization with the executable profile contract.

**Acceptance:** a complete model-proposed service survives sanitization and reaches provisioning and readiness checks. Cover a service-dependent app across discovery and repair, rather than testing the planner and executor separately.

### 3. P1 — Over-budget inference usage is discarded

Code: `explore/agent.py:350`, `explore/agent.py:370`, `explore/agent.py:477`.

`record_inference_usage` raises when a completed response exceeds the per-job budget, before persisting the updated usage or recording those tokens in the rolling meter. The next planner availability check reads the old usage and still allows another call. Rolling-budget rejection also occurs before actual consumed usage is persisted.

**Controlled reproduction:** with a 100-token budget, two simulated completed responses each reported 150 tokens. Both raised `inference_budget`, but persisted usage remained `null` and `inference_available()` still returned true. The simulated completed calls consumed 300 tokens without advancing the stored counter.

**Required fix:** retain actual usage for every completed call even when its result is rejected. Record exhaustion durably, account for those tokens in rolling usage, and check remaining budget before sending further requests. Bound request size against the remaining allowance.

**Acceptance:** the response that crosses the limit remains accounted for; subsequent planning and repair cannot make another inference request. Test both per-job and rolling-limit crossings.

### 4. P2 — Sanitization silently weakens readiness and process settings

Code: `explore/plan_llm.py:284`, `explore/plan_llm.py:317`, `explore/verify.py:410`.

`_clean_probes` drops supported HTTP `body_contains`, retries, and interval settings. `_clean_processes` also drops supported `stop_signal` and `max_restarts`. The resulting profile can pass validation while behaving differently from the proposed plan.

**Controlled reproduction:** an HTTP probe required the response body to contain `application healthy`. Sanitization removed that condition. For the same simulated HTTP 200 response with `body_match:0`, the original probe failed and the sanitized probe passed.

**Required fix:** preserve supported pass criteria and process settings, validating their values. Explicitly reject unsupported fields rather than silently removing conditions that affect readiness or execution.

**Acceptance:** a non-matching HTTP body still fails after discovery or repair sanitization. Declared restart limits and stop signals reach the supervisor unchanged. Test the proposal-to-execution path.

### 5. P2 — Equivalent launch declarations can start the application twice

Code: `explore/profile.py:287`, `explore/profile.py:296`, `explore/verify.py:729`, `explore/verify.py:243`.

Launch deduplication compares only explicitly declared environment settings. Actual launch later merges in a default `PORT`. A declared process with `env.PORT=5000` and an otherwise identical run command without explicit environment are considered different, although both ultimately run with `PORT=5000`.

**Controlled reproduction:** a valid webapp profile with one declared process and its matching run command produced two stack launch decisions:

```json
[{"name":"web","argv":["npm","start"],"effective_env":{"PORT":"5000"}},{"name":"run-0","argv":["npm","start"],"effective_env":{"PORT":"5000"}}]
```

A second server can fail to bind its port and trigger unnecessary repairs or readiness failure. The reproduction verifies duplicate orchestration decisions; it did not start a real application.

**Required fix:** compare launch identities using the same resolved working directory and effective environment used by execution, or make process/run-command ownership explicit. Preserve intentional launches with genuinely different configuration.

**Acceptance:** explicitly declaring the default port does not introduce an extra launch. Intentionally distinct effective environments remain distinct.

## Earlier findings now addressed in code

| Earlier finding | Current evidence |
|---|---|
| Unexpected worker exceptions bypass finalization | Generic exception handling and worker-level scan/receipt/cleanup regression tests |
| Discovery and repair have no inference path | `plan_llm.py` and agent entry points are wired into discover/install/verify; integration defects are listed above |
| Profile fields accepted without execution | Services, environment, supervision, HTTP/TCP/command probes, and rejection of unsupported modes have implementation and tests |
| Timeout alone proves absorption | Tracked process/group, guest bound, termination checks, scoped claims, and negative tests |
| Aliased advisory records inflate counts | Alias grouping, source severity provenance, and grouping/count regression tests |
| Canary attempts are labeled isolation bypasses | Dedicated attempt gate reason and transmission outcomes, with backend/UI handling |
| Failed SSH can pass host cleanup acceptance | Return-code and inventory validation, negative tests, and release evidence gating |
| Ambient SOCKS proxy breaks unit tests | Proxy isolation in the unit-test configuration; normal invocation now passes |

These entries describe code and local test evidence. They do not establish fresh live sandbox acceptance or eliminate the cancellation race described above.

## Validation and remaining release evidence

| Check | Result |
|---|---|
| Python Ruff lint and format | Passed; 100 Python files formatted |
| Python suite, normal process environment | 450 passed, 1 skipped |
| Acceptance evidence-helper tests | 31 passed |
| Frontend lint, Knip, type checking, unit tests, production build | Passed; 24 frontend tests |
| Python runtime actually used | 3.9.6; `.python-version` specifies 3.12 |
| Live PostgreSQL test | Skipped; requires `KILLHUB_TEST_POSTGRES_URL` |
| Fresh Vultr inference / Microsandbox lifecycle / host inventory | Not exercised in this review |

Before release, run the checks on Python 3.12 and execute the release acceptance suite against the deployed commit, including real non-fixture planning/repair, cancellation during finalization, PostgreSQL, restart recovery, expiry, image replacement, and independently observed cleanup.

The fix-only checklist is [REMAINING_FIXES.md](REMAINING_FIXES.md).
