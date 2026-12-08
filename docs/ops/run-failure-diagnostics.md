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

### Production database (`machina-postgres-1`, full history as of 2026-12-08)

`session_runs` state totals: 79 `succeeded`, 12 `failed`, 1 `cancelled`,
1 `queued` (**12 failed out of 92 terminal runs, ~13.0%**).

Terminal and reconciling `run_state` entries (`session_entries`,
`kind='run_state'`):

| state | reason_code | entries | entries with non-null `detail` |
|---|---|---:|---:|
| `succeeded` | *(null)* | 78 | 0 |
| `succeeded` | `cancel` | 1 | 0 |
| `failed` | `model_round_failed` | 8 | 0 |
| `failed` | `round_budget_exhausted` | 2 | 0 |
| `failed` | `step_unexpected_failure` | 1 | 0 |
| `failed` | `contract_rejected` | 1 | 0 |
| `cancelled` | `cancelled` | 1 | 0 |
| `outcome_unknown` | `reconciling` | 3 | 0 |

- **`detail` is NULL on 100% of failed entries** (0 of 12).
- Every recorded run artifact uses one model profile: all 546
  `session_provider_artifacts` rows are `litellm` / `glm53flash`.
- The 4 non-`model_round_failed` failures (`round_budget_exhausted` ×2 on
  2026-11-09, `step_unexpected_failure` ×1 on 2026-11-07,
  `contract_rejected` ×1 on 2026-11-12) and the 3 `outcome_unknown`
  (`reconciling`) transitions are distinct failure/reconciliation classes
  and are **not** attributed to upstream rate limiting or quota exhaustion.

### Worker logs (`machina-mai-worker-1`, started 2026-11-30T16:15:05Z)

- Covers 7 of the 8 `model_round_failed` runs (`2026-12-04 21:43:43Z`
  through `2026-12-08 08:59:58Z`; the 8th on `2026-11-22` predated this
  container).
- Every occurrence prints only
  `session runner: model round failed: runtime_error` followed by the DBOS
  traceback of the re-raised `SessionRunFailed: model_round_failed`. The
  original upstream exception never appears in Machina logs.

### Shared proxy logs (`litellm`, started 2026-12-07T11:43:53Z)

- **Methodology and window:** the host `litellm` container serves multiple
  clients and model groups (e.g. host/LAN clients calling `/v1/responses`
  and multiple model groups) and writes multiple log lines per failed
  request; container-wide `429` log-line counts therefore cannot be treated
  as Machina failures. To isolate Machina traffic, proxy logs from
  container start (`2026-12-07T11:43:53Z`) through `2026-12-08` were
  filtered to `machina-mai-worker-1`'s Docker IP on the proxy network
  (`172.19.0.16`) on `POST /chat/completions`.
- **Scoped HTTP requests vs Machina runs:** `172.19.0.16` issued **9 HTTP
  requests** in that window — 3 `200 OK` and **6 `429 Too Many Requests`**.
  Those 6 HTTP 429 requests map to **2 failed Machina runs** (3 attempts
  per run: initial request + 2 OpenAI SDK retries):
  - Run `cbdc4af8-4be1-5f35-a768-ab551f24b0ce` (settled `failed` /
    `model_round_failed` at `2026-12-08 08:56:45.191Z`): 3 × `429` at
    `08:56:37.650Z`, `08:56:41.143Z`, `08:56:45.172Z`.
  - Run `55da7e50-aa56-5849-9f4a-fc68a4b08792` (settled `failed` /
    `model_round_failed` at `2026-12-08 08:59:58.889Z`): 3 × `429` at
    `08:59:51.375Z`, `08:59:55.135Z`, `08:59:58.867Z`.
- For all 6 requests, the proxy logged model group
  `z-ai-coding/glm-5.3-flash`, upstream `openai.RateLimitError` HTTP 429
  (`code: '1310'`, `Weekly/Monthly Limit Exhausted`), and
  `no fallback model group was found for it`.
- **Attribution boundary:** the other 6 historical `model_round_failed`
  runs (`2026-11-22` through `2026-12-07 11:28:25Z`) occurred before the
  current `litellm` container started (`2026-12-07T11:43:53Z`). Because
  Machina logs only `runtime_error` and earlier proxy logs are not
  retained, the exact upstream cause of those 6 earlier `model_round_failed`
  runs is **unverified** from available logs.

## Root cause

### Why the confirmed incidents failed

For the two confirmed `2026-12-08` incidents (`08:56:45Z` and `08:59:58Z`),
Machina's sole observed profile (`litellm` / `glm53flash`) routes through
the shared LiteLLM proxy to `z-ai-coding/glm-5.3-flash`, which has no
fallback model group configured in the proxy router. While that upstream
group's quota is exhausted, every model round routed to it receives HTTP
429 across all retries and settles `failed` / `model_round_failed`.

The 6 earlier `model_round_failed` runs used the same single profile
(`litellm` / `glm53flash`), but their upstream HTTP error cannot be
confirmed retroactively from logs. The 4 non-model failed runs
(`round_budget_exhausted`, `step_unexpected_failure`, `contract_rejected`)
represent separate, non-quota failure classes that are equally opaque on
the chat surface due to the four detail drops below.

### Why the failure is opaque — four compounding detail drops

1. **Category collapse at capture.** `_round_model`
   (`backend/src/mai/agents/session_runner.py`, lines 1242–1260) catches the
   provider exception. pydantic-ai 2.60 surfaces an upstream HTTP error
   (including 429) as `ModelHTTPError`, whose MRO is
   `ModelHTTPError → ModelAPIError → AgentRunError → RuntimeError`, so
   `_safe_error_identity` (`backend/src/mai/agents/session_runner.py`, lines 1333–1370) maps it to the
   generic category `runtime_error` (no provider-specific classes are
   registered in `_ERROR_CATEGORIES` ahead of `RuntimeError`). The E2
   value-free policy then discards everything else: the HTTP status and
   provider error appear in no Machina log and no durable record.
2. **Settlement drops `detail` (defect).** `_session_failed` builds
   `{"state": "failed", "reason": reason, "detail": detail}` and
   `_round_model` attaches `stage.evidence` as that detail — but the
   normal path of `_session_settled`
   (`backend/src/mai/agents/session_runner.py`, lines 3183–3194) passes only
   `reason_code=summary.get("reason")` to `_record_session_state` and
   never forwards `summary["detail"]`. Only the missing-facade path
   (`_settle_without_facade`) persists a detail. The contract and store
   fully support it (`RunStateEntry.detail`, bounded by
   `MAX_DETAIL_CHARS = 500`, `backend/src/mai/contracts/sessions.py` line 672), which is why
   every failed entry in production has `detail = NULL`.
3. **Frame omits `detail`.** `ServerRunStateFrame`
   (`backend/src/mai/session_channel.py`, lines 596–610, `_run_state_frame`)
   carries `run_id`, `state`, `reason_code` only. (Committed entry frames
   do carry the full payload, so this is not the blocking drop for the
   chat panel.)
4. **UI ignores what it has.** `SessionChatPanel.svelte`
   (`frontend/src/lib/panels/SessionChatPanel.svelte`, lines 574–601 and 626–637)
   derives `serverRunState` with only `run_id` and `state`, and
   `noticeLabel` maps `failed` to the fixed string `'The run failed.'`.
   The committed `run_state` entry payload in the panel's cache already
   carries `reason_code` (and, once F1 lands, `detail`).

## Fix plan

Ordered by leverage; F1–F3 are Machina code changes, F4 covers deployment
routing configuration vs manual profile options.

- **F1 — persist the settlement detail (backend, the core defect).**
  Forward `detail=summary.get("detail")` in the normal-path
  `_record_session_state` call in `_session_settled`
  (`backend/src/mai/agents/session_runner.py`, lines 3183–3194). One argument; no contract or schema
  change — `RunStateEntry.detail` already exists. Regression test: settle
  a run via `_session_failed(..., detail=...)` and assert the durable
  `run_state` entry carries the detail.
- **F2 — provider-aware failure categories (backend).** Register trusted
  provider exception classes in `_ERROR_CATEGORIES`
  (`backend/src/mai/agents/session_runner.py`, line 1350) ahead of `RuntimeError`/`Exception`:
  `pydantic_ai.exceptions.ModelHTTPError` → `provider_http_error` (its
  `status_code` is a bounded integer, safe to append as
  `provider_http_error:<status>` after explicit E2-policy sign-off — the
  status code is not user data), `openai.APITimeoutError` /
  `httpx.TimeoutException` → `timeout_error` (already present),
  `openai.APIConnectionError` → `provider_unavailable`,
  `openai.AuthenticationError` / `openai.PermissionDeniedError` →
  `provider_auth`.
  - In `_round_model`, classify `ModelHTTPError` with `status_code == 429`
    as stage reason `model_rate_limited` (distinct from generic
    `model_round_failed`). HTTP 429 alone indicates **rate limiting**
    (transient RPM/TPM throttling *or* quota exhaustion) — do **not**
    classify every 429 as quota exhaustion.
  - Emit a quota-specific reason (e.g. `model_quota_exhausted`) **only**
    if a separate, explicitly defined, value-free classifier recognizes a
    trusted safe quota signal (for example, an allowlisted structured
    provider error code inspected in code without persisting raw upstream
    messages). Any 429 without that explicit signal stays
    `model_rate_limited`.
- **F3 — surface reason and detail in the terminal notice (frontend).**
  In `frontend/src/lib/panels/SessionChatPanel.svelte` (lines 574–601, 626–637), extend
  `serverRunState` to retain `reason_code` and `detail` from the committed
  `run_state` entry and render mapped copy in `noticeLabel`:
  - `model_rate_limited` → neutral rate-limit copy, e.g. `"The model
    provider rate-limited the request — wait and retry."` (never claiming
    weekly/monthly quota exhaustion for an undifferentiated 429).
  - `model_quota_exhausted` *(only if the separate safe quota signal in F2
    is implemented)* → quota-specific copy, e.g. `"The model provider's
    usage quota is exhausted — switch model or wait for reset."`
  - `model_round_failed` → `"The model call failed."`
  - `approval_expired` → `"The approval wait expired."`
  - `round_budget_exhausted` → `"The run exceeded its round budget."`
  - `contract_rejected` → `"The run was rejected by a session contract
    rule."`
  - `step_unexpected_failure` → `"A workflow step failed unexpectedly."`
  - fallback → `"The run failed (<reason_code>)."` (or `"The run failed."`
    when `reason_code` is absent), with the bounded `detail` appended when
    present.
  The data is already in the panel's committed entry cache; no wire-schema
  change is required.
- **F4 — mitigate single-model-group exposure (deployment vs manual vs
  optional future code).**
  - *Automated failover (deployment/proxy config):* configure
    `router_settings.fallbacks` in the shared LiteLLM proxy for the
    `z-ai-coding/glm-5.3-flash` model group (proxy logs show other model
    groups already have fallbacks configured, while this group has none).
    This is the configuration-only path that retries automatically on
    another model when upstream 429/5xx occurs. Document the routing and
    fallback expectation in `deploy/DEPLOYMENT.md`.
  - *Second Machina model profile (manual switchover only — not automatic
    fallback):* `SessionRunExecutor.bind_model` / `build_model_for`
    (`backend/src/mai/agents/session_runner.py`, lines 536–558) pins one
    `(connection, profile)` pair per run, and `build_model`
    (`backend/src/mai/agents/models.py`, lines 850–903) constructs a single
    `OpenAIChatModel` with no fallback chain. Adding a second Machina
    profile gives operators a **manual** switchover choice, but does
    **not** provide automatic failover when the pinned profile fails.
  - *Machina-side automatic fallback (separate optional implementation):*
    if automatic fallback inside Machina itself is desired, scope it as a
    dedicated code feature (`models.py` + `session_runner.py`) with
    ordered fallback selection, per-round model provenance/pinning under
    C06/E2, and dedicated failover/exhaustion tests.

Out of scope (unchanged): the E2 value-free policy itself — no raw
provider messages or payloads are persisted; F2 only widens the fixed
category vocabulary (plus the bounded numeric HTTP status, if approved,
and an optional code-side allowlist check for a safe quota signal).

## Verification

- **Backend (`pytest backend/tests/test_session_runner.py`):**
  - F1: settle a run via `_session_failed(..., detail=...)` and assert the
    durable `run_state` entry persists `detail`.
  - F2 (both 429 paths):
    1. Transient/generic `ModelHTTPError(429)` without a quota signal
       settles with `reason_code='model_rate_limited'` (never a
       quota-exhausted reason) and the provider-aware safe category.
    2. If the optional safe quota signal classifier is implemented, a
       `ModelHTTPError(429)` matching that trusted signal settles with
       `reason_code='model_quota_exhausted'` while still persisting no raw
       upstream error message.
    3. Non-429 `ModelHTTPError` (e.g. 500/503), timeout, connection, and
       auth errors map to their distinct categories; existing settlement
       cases (including the M3 approval-expiry test) remain green.
- **Frontend (vitest coverage for `SessionChatPanel.svelte`):**
  - Test `noticeLabel` for both 429 notices: `model_rate_limited` renders
    neutral rate-limit copy (does **not** claim quota exhaustion), and
    `model_quota_exhausted` (when implemented) renders quota-specific copy.
  - Test `model_round_failed`, `round_budget_exhausted`,
    `approval_expired`, `contract_rejected`, `step_unexpected_failure`,
    unknown `reason_code`, missing `reason_code`, and bounded `detail`
    rendering.
- **Deployment / live:**
  - After F1–F3: trigger a model-round failure and verify the durable
    `run_state` entry carries `reason_code` + `detail` and the chat
    surface renders the mapped notice instead of bare `The run failed.`.
  - After F4 proxy fallback: verify LiteLLM routes
    `z-ai-coding/glm-5.3-flash` onto its fallback group on upstream 429.
    If a second Machina profile is also configured, verify manual profile
    selection separately (without claiming automatic failover).
