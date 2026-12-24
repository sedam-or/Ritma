---
id: T-104a
title: Serve the SPA shell before setup and repair the stale tenant-gate tests
milestone: M1
status: in_progress
depends_on: [T-104]
spec_refs: [ARC-04, FE-01, FE-10]
estimated_size: S
---

## Goal
A fresh install can load the web app, so the setup wizard can be shown. The setup gate keeps blocking every tenant API route.

## Context
- FE-01: any non-`/api`, non-asset GET falls back to `index.html`.
- FE-10: the SPA loads first, then reads `/setup/status` and redirects to `/setup`.
- T-104 AC5 gates `/api/v1/people`. Its context also gates every other path, which returns 503 for `/` and breaks FE-01 and `web/e2e/smoke.spec.ts` (TD-211).
- TD-209 quarantines `suspended_is_read_only` and `unprovisioned_gate` because later tasks added routes behind the gate.

## Scope
### In
- Apply the unprovisioned gate to `/api` and `/api/*` only.
- Update the two stale tests and remove their quarantine entry.
### Out
- The `setup_required` status code (503 in code, 409 in spec 20 D-33).
- Tenant resolution, the suspended gate, and the other TD-209 quarantine entries.

## Files
| Path | Change |
|---|---|
| `crates/eq-api/src/tenant.rs` | gate only API paths |
| `crates/eq-api/tests/tenant.rs` | update expectations |
| `.config/nextest.toml` | remove the `eq-api::tenant` entry |

## Security
- Static files are public build output and carry no tenant data.
- Every `/api` path except the declared setup routes stays blocked before setup (deny by default).

## Acceptance criteria
- AC1. No tenant + GET `/` → 200. GET `/api/v1/people` → 503 `setup_required`. → `unprovisioned_gate`
- AC2. A suspended tenant: POST → 423; an anonymous GET passes the tenant gate and gets 401. → `suspended_is_read_only`

## Tests to write
| File | Tests |
|---|---|
| `crates/eq-api/tests/tenant.rs` | `unprovisioned_gate`, `suspended_is_read_only` |

## Definition of done
- Both tests pass, `make e2e` passes, and the Rust checks in AGENTS.md §3 pass.

## Report
- **Plan:** update the two tenant tests, see `unprovisioned_gate` fail, gate only API paths, remove the quarantine entry.
- **Assumptions:** `setup_required` keeps status 503 (out of scope).
- **AC → tests:** AC1 `unprovisioned_gate`; AC2 `suspended_is_read_only`.
- **Checks run:** `unprovisioned_gate` failed before the fix (503, expected 200). After the fix the `tenant` tests passed (2/2); `cargo fmt --check`, `clippy -D warnings` and `tasks-lint.py` passed.
- **Not run locally:** the full workspace tests (the other `eq-api` tests need a prepared database) and `make e2e`. Both are left to CI.
- **Security:** only non-API paths are newly reachable before setup; they serve embedded public files.
- **Follow-ups:** spec 20 D-33 says 409 for `setup_required`, the code returns 503; `login_constant_time` failed on `dev` CI.

## Questions

## Review
