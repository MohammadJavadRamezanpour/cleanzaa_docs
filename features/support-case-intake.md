# Support case intake

## Purpose and current scope

The Phase 1 support foundation lets a signed-in customer or cleaner record a general service, payment, safety, or other concern without a Before Photo, special guarantee, or 24-hour deadline. It stores the case and an attributed creation event. The creator can list their own cases. A separately allowlisted administrator can see a redacted case queue and open a case detail with an audited read. Cases are now conversations (see **Conversations and resolution** below): the reporter and staff exchange messages, and staff resolve or reopen a case. There are still no attachments, order link or notifications. It does not promise live support or an emergency response. Those are separate delivery and operating requirements in [ADR 0008](../adr/0008-phase-1-boundaries-and-support.md).

`SUPPORT_CASES_ENABLED` defaults to `false`. Production configuration rejects `true` while the retention and legal-hold process, staffing and response workflow, escalation path, and customer wording are unresolved. Controlled local or staging tests use synthetic descriptions. `SUPPORT_REVIEWER_USER_IDS` defaults to an empty JSON list of UUIDs and must explicitly name the mapped Auth0 admin users permitted to inspect cases in those tests. General administrators are denied. The flags do not clear any launch gate in [ADR 0008](../adr/0008-phase-1-boundaries-and-support.md) or [ADR 0002](../adr/0002-phase-1-personal-data.md).

## API contract

`POST /support/cases` requires a valid customer or cleaner session cookie, matching `X-CSRF-Token`, an allowed `Origin` when supplied, and `Idempotency-Key` (1–128 characters). The JSON body has exactly `creator_role` (`CUSTOMER` or `CLEANER`), `category` (`SERVICE`, `PAYMENT`, `SAFETY`, or `OTHER`), and `description` (10–2000 characters after trimming). The requested role must be present in the authenticated user's roles. A user with both roles chooses which role the case represents. No order ID, file, contact detail, payment instruction, or requested remedy is accepted in this slice.

The response is `201` with `id`, `creator_role`, `category`, `description`, `status: "OPEN"`, and an explicit-offset ISO 8601 `created_at`. Retrying the same key and normalized body for the same user returns the original `201` response. Reusing the key with different content returns `409 CONFLICT`. Missing or invalid authentication returns `401 UNAUTHENTICATED`; role mismatch or failed CSRF/origin check returns `403 FORBIDDEN`; malformed or extra fields, invalid category, missing key, or an invalid description return `422 VALIDATION_ERROR`. When the feature is disabled or no database session is configured, the endpoint returns `503 SERVICE_UNAVAILABLE`.

`GET /support/cases` requires a valid customer or cleaner session and returns only that user's cases, newest first, as `{ "items": [...], "next_cursor": UUID | null }`. Optional `cursor` is a case UUID from a previous page and must belong to the same user; another user's or an unknown cursor returns `404 NOT_FOUND`. Optional `limit` defaults to 20 and permits 1–50. The response uses `Cache-Control: no-store`; there is no cross-user case search. Both endpoints use the shared safe error envelope. They expose no payment or order state changes.

`GET /admin/support/cases` requires an Auth0 admin bearer token with valid signature, configured audience and client, MFA claim, mapped user, database `ADMIN` role, and explicit inclusion in `SUPPORT_REVIEWER_USER_IDS`. It returns newest-first `{ "items": [...], "next_cursor": UUID | null }`. Each queue item has `id`, `creator_role`, `category`, `status`, and `created_at`; description and creator ID are omitted. Optional `cursor` must reference an existing case or returns `404 NOT_FOUND`; `limit` defaults to 20 and permits 1–50. `GET /admin/support/cases/{case_id}` uses the same authorization, returns the case fields plus `creator_user_id`, and writes a `VIEWED` event with the reviewer ID in the same transaction before returning. An unknown ID returns `404 NOT_FOUND`. Both responses use `Cache-Control: no-store`. Missing/invalid auth is `401 UNAUTHENTICATED`, an authenticated admin outside the support allowlist is `403 FORBIDDEN`, invalid parameters are `422 VALIDATION_ERROR`, and a disabled feature or missing database session is `503 SERVICE_UNAVAILABLE`. These endpoints do not assign, reply to, or close a case.

## Persistence and safety

Migration `0013_support_case_intake` adds `support_cases` and `support_case_events`. A case references the creating user and records role, category, description, OPEN status, idempotency key, request fingerprint, and server timestamp. PostgreSQL checks constrain the role, category, OPEN-only status, and description length. A unique `(creator_user_id, idempotency_key)` constraint and transaction-scoped advisory lock make duplicate creation safe; the creation event is in the same transaction. The event references the case and actor and uses a server timestamp. Migration `0014_support_case_review` expands the event check to permit `VIEWED` for audited staff detail reads. Future case actions must expand the state and event constraints in a reviewed migration.

Descriptions may contain sensitive personal information. They are not logged by the request logger or returned to other users. Staff queue rows omit descriptions; an allowlisted detail read records the actor. The schema uses restricted foreign keys until the approved export, retention, deletion, and legal-hold rules are implemented. Do not drop these tables after real cases exist without a data-preservation decision. Staff viewing is not an outcome: a populated case cannot yet be treated as operationally handled.

## Conversations and resolution

A case is `OPEN` or `RESOLVED`. The reporter and staff exchange messages; staff resolve or reopen the case.

| Route | Who | Request | Answer |
| --- | --- | --- | --- |
| `GET /support/cases/{case_id}` | the reporter (session) | — | `200` case with `messages` |
| `POST /support/cases/{case_id}/messages` | the reporter (session, `X-CSRF-Token`, `Idempotency-Key`) | `{"body": "…"}` | `201` message |
| `GET /admin/support/cases?status=OPEN|RESOLVED` | staff | optional `status`, `cursor`, `limit` | `200` queue |
| `GET /admin/support/cases/{case_id}` | staff | — | `200` case with `creator_user_id`, `creator_phone` and `messages`; records `VIEWED` |
| `POST /admin/support/cases/{case_id}/messages` | staff (`Idempotency-Key`, allowed `Origin`) | `{"body": "…"}` | `201` message |
| `POST /admin/support/cases/{case_id}/status` | staff (allowed `Origin`) | `{"status": "OPEN" \| "RESOLVED"}` | `200` case with messages |

- A message body is trimmed and must be 2–2,000 characters (`422` otherwise). Each message has `id`, `author` (`CREATOR` or `STAFF`), `body` and `created_at`, and conversations are ordered by time. The time comes from the application clock so messages written within one transaction keep their order.
- The same author, key and text again returns the original message; the same key with different text returns `409`. A per-author, per-key advisory lock serializes retries.
- A reporter can read and write only their own case (`404` otherwise) and can write only while it is `OPEN` (`409` once resolved). Staff can also write on a resolved case, for example to explain the outcome.
- Setting the status a case already has changes nothing. A change records a `RESOLVED` or `REOPENED` event, and every message records `MESSAGED`, each attributed to its author's user ID.
- **Staff** are either an Auth0 MFA administrator listed in `SUPPORT_REVIEWER_USER_IDS`, or the demo [operator panel](admin-data-panel.md) session in `X-Admin-Token`. The operator can already read and edit every row through the panel, so the reviewer list does not apply to it. Migration `0025_operator_accounts` links every operator account to a local user with the `ADMIN` role, so operator actions are attributed like any staff action. That user's placeholder phone starts with `op-` and can never pass the phone-code validator.
- Migration `0026_support_conversations` allows `RESOLVED` on cases and the new event types, and adds `support_case_messages`. Downgrade refuses while messages, resolved cases or new events exist.

**Screens.** Customers open `/assistenza` (linked from their orders) and cleaners `/assistenza?as=worker` (linked from their jobs). They report a problem with a category and description, see their cases with an Open or Resolved badge, read the conversation and reply while the case is open. The page states at the top that it is not an emergency service and that there is no guaranteed response time, and tells people to call 112 in an emergency ([ADR 0008](../adr/0008-phase-1-boundaries-and-support.md)). The page is not at `/support`, because the staging proxy sends that path to the API. The operator panel's **Assistenza** tab lists open or resolved cases, opens one with the reporter's role and phone, shows the conversation, and offers a reply box plus **Segna come risolta** or **Riapri**. The tab carries a badge with the number of open cases.

The production gate is unchanged: `SUPPORT_CASES_ENABLED` is still refused in `production` until staffing, response, escalation and retention are approved.

## Verification

From `back/`, run `.venv/bin/alembic upgrade head`, `.venv/bin/alembic check`, `.venv/bin/pytest -q tests/test_support_cases.py tests/test_support_case_review.py`, `.venv/bin/pytest -q`, `.venv/bin/ruff check .`, `.venv/bin/ruff format --check .`, `.venv/bin/mypy app scripts`, and `.venv/bin/python -m scripts.export_openapi --check` against PostgreSQL. The tests cover auth, CSRF, role ownership, sequential and concurrent retries, changed-key conflicts, creator-only reads, event creation, normalized description limits, the default-disabled gate, reviewer allowlisting, redacted queue data, and audited detail reads. The generated OpenAPI artifact and frontend pinned contract must be updated together before delivery.

`tests/test_support_conversations.py` covers the linked operator user and that its phone cannot request a code, the operator queue with a status filter, detail with an attributed `VIEWED` event, staff and reporter messages with retry and key reuse, trimming and validation, a missing CSRF token, resolve and reopen including a repeated status, the reporter blocked on a resolved case, a stranger, and an anonymous staff call. `front/tests/support-api.test.ts` checks both sides' request shapes and headers.
