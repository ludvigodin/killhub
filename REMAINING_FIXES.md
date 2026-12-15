# Killhub — Remaining fixes

## P1 — Preserve cancellation ownership through finalization

- [ ] Make receipt and terminal-state publication atomic with cancellation ownership.
- [ ] Prevent an in-flight worker finalizer from replacing a cancelled result or receipt.
- [ ] Release admission capacity exactly once per job.
- [ ] Test cancellation after gate evaluation, during teardown, and immediately before terminal commit.

## P1 — Allow valid service plans through the planner

- [ ] Preserve and validate service health checks during proposal sanitization.
- [ ] Preserve permitted service environment, supervision, stop signal, and restart-limit fields.
- [ ] Align planner sanitization with the executable profile contract.
- [ ] Test service-dependent discovery and repair through provisioning and readiness.

## P1 — Account for inference that crosses a budget

- [ ] Persist actual usage for every completed inference response, including rejected over-budget results.
- [ ] Include consumed tokens in rolling usage when a limit is crossed.
- [ ] Record budget exhaustion durably and prevent subsequent inference calls.
- [ ] Check and bound the next request against the remaining allowance before sending it.
- [ ] Test both per-job and rolling-budget crossings, including subsequent repair attempts.

## P2 — Preserve readiness criteria and process settings

- [ ] Preserve supported HTTP body checks, probe retries, and probe intervals during sanitization.
- [ ] Preserve supported process stop signals and restart limits.
- [ ] Explicitly reject unsupported fields rather than silently weakening the proposed plan.
- [ ] Test that a non-matching HTTP body fails after discovery and repair sanitization.
- [ ] Test that supervisor settings reach execution unchanged.

## P2 — Deduplicate launches using effective configuration

- [ ] Resolve working directories and merge default environment values before comparing launch identities.
- [ ] Start matching process/run-command declarations once when their effective configuration is identical.
- [ ] Preserve intentional launches with different effective configuration.
- [ ] Test a matching process/run command where only the process explicitly declares the default `PORT`.

## Release verification

- [ ] Run the complete quality gates using the documented Python 3.12 environment.
- [ ] Run the live PostgreSQL checks, including migration of an existing ledger.
- [ ] Validate real non-fixture discovery and repair against Vultr Inference and Microsandbox.
- [ ] Run release acceptance for cancellation, restart recovery, host expiry, image replacement, and admission release.
- [ ] Retain the deployed commit, job IDs, receipts, and independent host cleanup evidence.
