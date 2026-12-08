# Operations — "The run failed": investigation and fix plan (MEGA-260)

Investigation of the frequent opaque `The run failed.` terminal notice in
the current installation, with a concrete fix plan. Evidence was collected
read-only from the production database and container logs on 2026-12-08.

## Symptom

The chat surface shows a bare `The run failed.` notice
(`frontend/src/lib/panels/SessionChatPanel.svelte`, `noticeLabel`) with no
indication of what failed or why, and the worker log names only a coarse
category. Operators cannot act without manual timestamp correlation
against proxy logs.

## Live evidence (2026-12-08)

Run-state distribution (`session_entries`, `kind='run_state'`, production
DB):

| state | reason_code | count |
|---|---|---|
| succeeded | — | 78 |
| failed | `model_round_failed` | 8 |
| failed | `round_budget_exhausted` | 2 |
| failed | `step_unexpected_failure` | 1 |
| failed | `contract_rejected` | 1 |
| outcome_unknown | `reconciling` | 3 |

- ~14% of terminal runs fail; 5 of the last 7 failures happened within 4
  days. **`detail` is NULL on 100% of failed entries.**
- Every run uses a single model profile: all 546 `session_provider_artifacts`
  rows are `litellm` / `glm53flash`.
- Worker log (`machina-mai-worker-1`): every failure prints only
  `session runner: model round failed: runtime_error`; the original
  exception never appears anywhere in machina logs.
- litellm proxy log (same host, `MAI_EMBEDDINGS_BASE_URL=http://litellm:4000/v1`):
  311 × `HTTP 429 - Weekly/Monthly Limit Exhausted` in 30 h; the router
  reports *no fallback model group* for the profile's group.

## Root cause

### Why runs fail so often

The installation has exactly one model profile bound to one upstream model
group. When that group's weekly/monthly quota is exhausted, the proxy
returns 429 for every call, every model round fails, and every run
settles `failed`. Neither machina (single profile) nor the litellm router
(no fallback group) has a fallback, so the failure is total and repeats
until the quota resets.

### Why the failure is opaque — four compounding detail drops

1. **Category collapse at capture.** `_round_model`
   (`backend/src/mai/agents/session_runner.py`, `_round_model` except
   block) catches the provider exception. pydantic-ai 2.60 surfaces an
   upstream 429 as `ModelHTTPError`, whose MRO is
   `ModelHTTPError → ModelAPIError → AgentRunError → RuntimeError`, so
   `_safe_error_identity` maps it to the generic category `runtime_error`
   (the MRO walk hits the `RuntimeError` entry before any provider-specific
   class — none are registered). The E2 value-free policy then discards
   everything else: the 429 status and the provider message appear in no
   machina log and no durable record.
2. **Settlement drops `detail` (defect).** `_session_failed` builds
   `{"state": "failed", "reason": reason, "detail": detail}` and
   `_round_model` attaches `stage.evidence` as that detail — but the
   normal path of `_session_settled`
   (`backend/src/mai/agents/session_runner.py:3183`) passes only
   `reason_code=summary.get("reason")` to `_record_session_state` and
   never forwards `summary["detail"]`. Only the missing-facade path
   (`_settle_without_facade`) persists a detail. The contract and store
   fully support it (`RunStateEntry.detail`, bounded by
   `MAX_DETAIL_CHARS = 500`, `contracts/sessions.py:672`), which is why
   every failed entry in production has `detail = NULL`.
3. **Frame omits `detail`.** `ServerRunStateFrame`
   (`backend/src/mai/session_channel.py`, `_run_state_frame`) carries
   `run_id`, `state`, `reason_code` only. (Committed entry frames do carry
   the full payload, so this is not the blocking drop for the chat panel.)
4. **UI ignores what it has.** `noticeLabel`
   (`frontend/src/lib/panels/SessionChatPanel.svelte:626-637`) maps the
   state to a fixed string. The committed `run_state` entry payload in the
   panel's cache already carries `reason_code` (and, once fix 2 lands,
   `detail`); the derived `serverRunState` extracts only `state`.

## Fix plan

Ordered by leverage; F1–F3 are code, F4 is deployment configuration.

- **F1 — persist the settlement detail (backend, the core defect).**
  Forward `detail=summary.get("detail")` in the normal-path
  `_record_session_state` call in `_session_settled`
  (`session_runner.py:3183`). One argument; no contract or schema change —
  `RunStateEntry.detail` already exists. Regression test: settle a run via
  `_session_failed(..., detail=...)` and assert the durable `run_state`
  entry carries the detail.
- **F2 — provider-aware failure categories (backend).** Register trusted
  provider exception classes in `_ERROR_CATEGORIES`
  (`session_runner.py:1350`) so the MRO walk classifies before the generic
  `RuntimeError`/`Exception` entries: `pydantic_ai.exceptions.ModelHTTPError`
  → `provider_http_error` (its `status_code` is a bounded int, safe to
  append as `provider_http_error:<status>` after an explicit E2-policy
  sign-off — the status code is not user data), `openai.APITimeoutError` /
  `httpx.TimeoutException` → `timeout_error` (already present),
  `openai.APIConnectionError` → `provider_unavailable`,
  `openai.AuthenticationError` / `PermissionDeniedError` → `provider_auth`.
  Additionally classify a 429 `ModelHTTPError` in `_round_model` as stage
  reason `model_rate_limited` (distinct from `model_round_failed`) so the
  UI and `job_events` can say "provider quota" instead of "failed".
- **F3 — surface reason and detail in the terminal notice (frontend).**
  In `SessionChatPanel.svelte`, extend the `serverRunState` derivation to
  keep `reason_code`/`detail` from the committed `run_state` entry and
  render them in `noticeLabel`: mapped human text per known reason
  (`model_rate_limited` → "The model provider's usage limit is exhausted —
  retry after the quota resets", `model_round_failed` → "The model call
  failed", `approval_expired` → "The approval wait expired",
  `round_budget_exhausted` → "The run exceeded its round budget",
  fallback → "The run failed: <reason_code>"), with the bounded `detail`
  appended when present. The data is already in the panel's entry cache;
  no wire-schema change is required.
- **F4 — remove the single point of failure (deployment).** Configure
  fallback model groups in the litellm router for the `glm53flash` group
  (the proxy's own error message names this gap), and/or bind a second
  machina model profile so a quota-exhausted upstream degrades to a
  fallback instead of failing every run. Record the chosen fallback in
  `deploy/DEPLOYMENT.md`.

Out of scope (unchanged): the E2 value-free policy itself — no raw
provider messages or payloads are persisted; F2 only widens the fixed
category vocabulary (plus the bounded numeric status, if approved).

## Verification

- Backend: `pytest backend/tests/test_session_runner.py` (settlement
  cases, incl. the M3 approval-expiry test) plus the new F1/F2 tests —
  assert `detail` and the new categories on durable entries.
- Frontend: the chat panel's vitest coverage for the terminal notice with
  a failed `run_state` entry carrying `reason_code`/`detail`.
- Live: force a model-round failure (e.g. quota-exhausted profile), then
  confirm the durable entry carries `reason_code` + `detail` and the chat
  surface shows the specific notice instead of bare `The run failed.`.
