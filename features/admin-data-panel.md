# Preview operator data panel

## Purpose and scope

The panel is the demo operator's single place to run the synthetic service. It
answers the three questions an operator asks every day, in plain language and
without SQL:

1. **Who is registered?** A searchable list of customers and cleaners with their
   phone, pricing level and document status.
2. **Who needs approving?** A queue of cleaners (and customers) whose sample
   documents wait for review, approved or rejected with one or two clicks.
3. **How much do we owe each cleaner?** Per-cleaner totals of the worker share
   of every accepted synthetic job, split into payable and upcoming.

It also keeps the original raw table browser for correcting a stuck row.

The overview reads stored values only. It implements no new domain rule: the
reflected schema, the verification review rules and the frozen quote snapshots
stay authoritative, and every constraint failure is reported to the operator
rather than worked around. It creates no order events, payment state, transfer,
payout, dispatch, notification or audit record. It is closed by default and must
never be enabled for real customer, worker, identity, payment or address data.

Non-goals: a live payout or "mark as paid" ledger, real money movement, per-row
permissions, a query console, CSV import or export, bulk edits, an audit trail
of operator changes, and any use in `production`.

## Access control

- `ADMIN_DATA_PANEL_ENABLED` is `false` by default. Configuration refuses to
  enable it outside `local` and `demo`.
- The panel has its own operator account in `admin_users`, with a
  PBKDF2-HMAC-SHA256 password hash (600,000 iterations, standard library only).
  The `0022_admin_login` migration seeds `admin` / `admin`; change that password
  before an operator uses the demo.
- `POST /admin/auth/login` returns an opaque 32-byte session token. Only its
  SHA-256 digest is stored in `admin_sessions`, and a session lasts 12 hours.
  The browser keeps the token in `sessionStorage` (`cleanzza_admin_token`) and
  sends it in the `X-Admin-Token` header; no cookie is involved, so no CSRF
  token is carried either. The dedicated header exists because the protected
  preview consumes `Authorization` for its own Basic authentication.
- Panel requests use `credentials: "same-origin"`. The protected preview is a
  same-origin reverse proxy that requires Basic credentials on every path, and
  `credentials: "omit"` suppresses the browser's cached credentials, so the
  proxy would answer `401` with an HTML body before the API saw the login.
- Every `/admin/data` request must carry a live token. A missing, expired or
  revoked token returns `401`; a disabled panel returns `503`.
- A supplied `Origin` header must be an allowed origin, using the existing
  origin check.
- `POST /admin/auth/password` checks the current password, stores the new one
  and revokes every other live session; `POST /admin/auth/logout` revokes the
  current one.
- The reverse proxy access gate still applies: the panel is only reachable
  behind the protected preview.
- The preview document-review routes (`GET /admin/cleaners/verification`,
  `PUT /admin/cleaners/verification/{cleaner_id}` and the customer equivalents)
  accept either the existing `X-Preview-Reviewer-Key` or a live operator token
  in `X-Admin-Token`, so the operator approves documents from the panel without
  a second secret. A request carrying the reviewer key is checked against the
  key only. With neither header, or an expired or unknown token, they return
  `401`; with the panel disabled an operator token returns `503`. These reviews
  record no reviewer identity, exactly as with the key.

This gate is deliberately narrower than the Auth0 MFA admin path in
[ADR 0005](../adr/0005-admin-managed-mfa.md): the panel is a demo-only tool, so
it uses the same preview key as the verification queues instead of adding a
second administrator identity model.

## API

All routes live under `/admin/data`, require an operator token, and return
`Cache-Control: no-store`.

Sign-in lives under `/admin/auth`:

| Route | Request | Answer |
| --- | --- | --- |
| `POST /admin/auth/login` | `{"username": "…", "password": "…"}` | `201` with `{"username": "…", "token": "…", "expires_at": "…"}` |
| `GET /admin/auth/session` | — | `200` with `{"username": "…", "expires_at": "…"}` |
| `POST /admin/auth/password` | `{"current_password": "…", "new_password": "…"}` (8–128 characters) | `204` |
| `POST /admin/auth/logout` | — | `204` |

### `GET /admin/data/tables`

Returns every reflected table with its row count. The Alembic bookkeeping table
`alembic_version` is not listed and cannot be addressed.

```json
{ "items": [{ "name": "users", "row_count": 4 }] }
```

### `GET /admin/data/tables/{table}`

Reads one page of rows, ordered by primary key.

| Parameter | Rules |
| --- | --- |
| `table` | `^[a-z][a-z0-9_]*$`, at most 63 characters |
| `limit` | integer 1–100, default 25 |
| `offset` | integer ≥ 0, default 0 |

```json
{
  "table": "user_roles",
  "primary_key": ["user_id", "role"],
  "columns": [
    {
      "name": "user_id",
      "type": "UUID",
      "nullable": false,
      "primary_key": true,
      "has_default": false
    }
  ],
  "rows": [{ "user_id": "…", "role": "CUSTOMER" }],
  "next_offset": 25
}
```

`next_offset` is the offset of the next page, or `null` on the last page. Row
values are JSON-safe: UUIDs and timestamps are ISO 8601 strings with offset,
decimals are exact strings, byte values are hexadecimal, JSON columns stay
structured, and SQL `NULL` is `null`.

### `POST /admin/data/tables/{table}`

Creates one row from `{"values": {…}}` and returns `201` with
`{"table": "…", "row": {…}}`. Omitted columns keep their database default, so a
generated identifier or timestamp can be left out.

### `PATCH /admin/data/tables/{table}`

Updates one row from `{"key": {…}, "values": {…}}` and returns `200` with the
stored row. `key` must name exactly the primary-key columns, which makes
composite keys such as `user_roles (user_id, role)` addressable. Primary-key
columns cannot be changed through this route.

### `POST /admin/data/tables/{table}/delete`

Deletes the row identified by `{"key": {…}}` and returns `204`. A `DELETE`
method is not used because composite primary keys travel in the body.

### `GET /admin/data/users`

Lists people who hold the `CUSTOMER` or `CLEANER` role, newest account first
(`users.created_at` descending, then user ID). Accounts that only hold `ADMIN`
or `SUPPORT` are not listed.

| Parameter | Rules |
| --- | --- |
| `role` | optional, `CUSTOMER` or `CLEANER` |
| `verification` | optional, `NOT_SUBMITTED`, `PENDING_REVIEW`, `APPROVED` or `REJECTED`; matches the latest document packet of the given role, or of either role when `role` is absent. A person without a packet is `NOT_SUBMITTED`. |
| `q` | optional, at most 80 characters; case-insensitive substring of the phone, the customer name, or the cleaner's first and last name |
| `limit` | integer 1–100, default 50 |
| `offset` | integer ≥ 0, default 0 |

```json
{
  "items": [
    {
      "user_id": "…",
      "phone": "+393330000002",
      "created_at": "2026-11-07T11:36:00Z",
      "roles": ["CLEANER"],
      "customer": null,
      "cleaner": {
        "cleaner_id": "…",
        "first_name": "Paolo",
        "last_name": "Benini",
        "review_status": "PENDING",
        "pricing_level": "EXPERT",
        "hourly_rate": "28.00",
        "verification": { "revision": 1, "status": "APPROVED", "can_accept": true, "documents": {} }
      }
    }
  ],
  "next_offset": null,
  "counts": {
    "customers": 4,
    "cleaners": 7,
    "customers_pending_verification": 1,
    "cleaners_pending_verification": 3
  }
}
```

`customer.verification` and `cleaner.verification` are the same snapshots the
customer and worker verification APIs return for the latest packet (including
`documents`, `can_book` or `can_accept`), or `null` before a first submission. A
cleaner whose review status is `REJECTED` or `DISMISSED` reports
`can_accept: false`, as the worker's own snapshot does. `counts` cover the whole
database, not the filtered page; pending counts use each person's latest packet.
An invalid `role`, `verification` or paging value returns `422`.

### `GET /admin/data/payouts`

Groups accepted synthetic jobs by the accepting cleaner and sums what each is
owed.

| Parameter | Rules |
| --- | --- |
| `from` | optional ISO date, inclusive |
| `to` | optional ISO date, inclusive; `from` after `to` returns `422` |

The period filters on the calendar day of `scheduled_start` in Europe/Rome.
Only accepted `demo_bookings` rows count (`ACCEPTED`, `ON_THE_WAY`,
`IN_PROGRESS`, `WORKER_COMPLETED`, `CONFIRMED`); `REQUESTED` and `CANCELLED`
rows owe nothing. For each job the amount owed is the `worker_amount` stored in
the draft's quote snapshot, which the pricing service froze at quote time as
the gross total minus the platform share. Nothing is recalculated. A job is
`payable` only once the customer has confirmed it (`CONFIRMED`), matching the
payout hold in [ADR 0007](../adr/0007-phase-1-fulfillment-states.md); every
other accepted job is upcoming, and each job carries its `status` so the screen
can show whether it is in progress or waiting for confirmation. Each job also
carries the customer's `rating` (1–5) and `rating_comment`, or `null`, and each
cleaner carries `rating_average` (one decimal, as a string, or `null`) and
`rating_count` over the listed jobs. Bookings
accepted before job progress existed stay upcoming until the worker finishes
them and the customer confirms.

```json
{
  "currency": "EUR",
  "from": "2026-12-01",
  "to": "2026-12-31",
  "payable_total": "242.67",
  "upcoming_total": "110.50",
  "items": [
    {
      "user_id": "…",
      "cleaner_id": "…",
      "first_name": "Lucia",
      "last_name": "Ferri",
      "phone": "+393330000001",
      "pricing_level": "STANDARD",
      "hourly_rate": "23.00",
      "payable_total": "97.75",
      "payable_jobs": 2,
      "payable_hours": 5,
      "upcoming_total": "39.10",
      "upcoming_jobs": 1,
      "jobs": [
        {
          "order_id": "…",
          "scheduled_start": "2026-12-02T08:00:00Z",
          "scheduled_end": "2026-12-02T11:00:00Z",
          "duration_hours": 3,
          "gross_total": "69.00",
          "platform_share": "10.35",
          "worker_amount": "58.65",
          "payable": true,
          "status": "CONFIRMED"
        }
      ]
    }
  ]
}
```

Items are ordered by payable total, then upcoming total, descending. Jobs are
ordered by scheduled start. Money values are two-decimal strings in EUR and
timestamps are UTC. The figures are synthetic: no transfer or payout exists,
and paying a cleaner leaves no trace here, so the period filter is how an
operator selects what to settle.

### Value conversion

A value is converted to the column type before it reaches PostgreSQL: integers,
exact decimals, booleans (`true`/`false`, case-insensitive), ISO 8601 date,
time and timestamp values (a timestamp without an offset is read as UTC), UUIDs,
and JSON values passed through. Every other column receives the string as
given. Strings are not trimmed or normalised beyond that, and column length
limits are enforced by the database.

## Errors

The standard error envelope applies.

| Status | Cause |
| --- | --- |
| `401` | Missing, expired or revoked token, or wrong credentials |
| `403` | Disallowed `Origin` |
| `404` | Unknown table, hidden table, unknown row, or no row matched the key |
| `409` | Unique, foreign-key or check constraint rejected the write |
| `422` | Malformed table name, unknown column, primary-key change, incomplete key, or a value that cannot be converted |
| `503` | Panel disabled or no database session |

A rejected write changes nothing: the failed statement is rolled back before the
error is returned.

## Operational behaviour

- The schema is reflected on every request, so a newly migrated table appears in
  the panel without further code. Reflection also means the panel is as current
  as the deployed database, not the deployed models.
- Reads and writes use one session each; deletes and updates report a missing
  row instead of silently succeeding.
- The panel exposes the same rows the demo uses, including `users`,
  `auth_sessions` (hashed tokens only), `otp_challenges` (hashed codes and IP
  hashes), verification packets and order snapshots. It shows column values but
  never raw tokens, codes or file content, because those are stored hashed or in
  private storage.
- Operator edits are not attributed and not event-sourced. That is acceptable
  for synthetic data and is one more reason the panel stays off in production.
- Each operator account is linked to a local user with the `ADMIN` role
  (`admin_users.user_id`, migration `0025_operator_accounts`). Operator actions
  that record a staff user, such as support messages, file reads or review
  decisions, are attributed to that user. Its placeholder phone starts with
  `op-`, cannot request a sign-in code, and is not listed in the users view.
- The panel hides `alembic_version`, `admin_users` and `admin_sessions` from the
  table list, so password and token hashes are not browsable. The
  `0022_admin_login` migration creates the two account tables and seeds the demo
  operator.
- The users and payouts reads live in `app/admin_data/overview.py` and query
  the auth, customer, cleaner, verification and order tables directly. This is a
  deliberate exception to the module boundary, matching the reflected table
  browser: the panel is a demo-only database tool, the reads change nothing, and
  they reuse each module's own verification snapshot functions. Live admin
  reporting must go through module services instead.

## Screen

`/admin/data` opens a sign-in card, then an operator app with five sections
chosen by `?view=`:

| View | What the operator does |
| --- | --- |
| `overview` (default) | Sees three action cards (cleaners waiting for approval, amount payable this month, registered people) and the latest five sign-ups. |
| `users` | Searches by name or phone, filters All / Customers / Cleaners, and expands a row for phone, sign-up time, level and rate, document status, whether the person can book or accept requests, and shortcuts to review, payouts or the raw row. |
| `approvals` | Works through a queue of people whose latest packet is pending, with Cleaners and Customers tabs and counts. Each document shows its sample thumbnail (click to enlarge) with Approve / Reject; rejection asks for the reason. **Approve all** (after a confirmation) is offered when every pending sample is clear. Unreadable or expired samples cannot be approved, and a Bologna resident is flagged as outside the service area. After a decision the next person opens. |
| `payouts` | Picks This month, Last month, All, or steps month by month, and sees the payable total, how many cleaners to pay, the upcoming total and one row per cleaner; a row expands to the job list with customer price, commission and worker share. **Copy summary** copies a plain-text list of names, phones and amounts. |
| `support` | Reads customer and cleaner reports, replies in the conversation, and resolves or reopens them ([support cases](support-case-intake.md)). |
| `database` | The original table browser: tables in a side list with row counts, rows in a scrollable table with pinned Edit / Delete actions, and the create or edit form. |

`account` holds the password change and sign-out. Older links such as
`/admin/data?table=users` open the database view. The database view keeps
`table`, `mode` and `key` in the query string, so each table and each edit or
create form still has its own URL.

Below 900px the app is a single column with a top bar and a bottom tab bar;
from 900px a navy sidebar holds the sections, the operator name and sign-out.
The approvals tab carries a badge with the number of pending people. The panel
uses its own stylesheet (`app/admin/data/admin-panel.css`) and does not change
the customer or worker screens.

`/admin/reviews` remains the managed Auth0 reviewer for real private evidence,
and `/admin/verification` remains the reviewer-key page; the operator panel no
longer links to either because its approvals view covers the preview packets.

## Verification

From `back/`:

```text
.venv/bin/pytest -q tests/test_admin_data_api.py tests/test_admin_login_api.py tests/test_admin_overview_api.py
.venv/bin/pytest -q
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/mypy app
.venv/bin/python -m scripts.export_openapi --check
```

`tests/test_admin_overview_api.py` signs in as the operator and proves that the
token reviews cleaner and customer packets without the reviewer key (and that
the key still works alone), that users are listed newest first with roles,
names, rates and latest packets, filtered by role, document status, name and
phone and paged, that admin-only accounts are excluded, and that payouts sum the
stored worker amount per cleaner, exclude requested and cancelled jobs, split
payable from upcoming, honour Europe/Rome month boundaries and reject an
inverted period.

The login tests sign in and out, reject wrong credentials, a disabled panel and
a foreign origin, restore a session, change the password, and prove that the old
password stops working while the other sessions are revoked. The data tests sign
in first, reject a missing or expired token, list reflected tables without the
hidden ones, read composite-key metadata, create, update and delete a user row,
and prove that a duplicate phone, an unknown column, a primary-key change, an
unconvertible value and a missing row are rejected without changing stored data.

From `front/`:

```text
npm test
npm run lint
npm run typecheck
npm run contract:check
npm run format:check
npm run build
```

`front/tests/admin-overview-api.test.ts` checks the users, payouts and operator
review request shapes, the `X-Admin-Token` header without a reviewer key and the
same-origin credentials; `front/tests/admin-format.test.ts` checks euro
formatting, Rome month periods across a year boundary and name fallbacks.
`front/tests/admin-auth-api.test.ts` checks the login body, the `X-Admin-Token`
header on signed-in calls, the retained same-origin credentials and the error
mapping; `front/tests/admin-data-api.test.ts` checks that header, the retained
credentials, paging parameters and the create, update and delete request shapes.

## Rollout

1. Deploy the API, which applies the `0022_admin_login` migration, then the
   website.
2. Set `ADMIN_DATA_PANEL_ENABLED=true` in the protected preview only.
3. Make sure the protected preview forwards `/admin/data/users` and
   `/admin/data/payouts` to the API like the other `/admin/data/…` API routes,
   while `/admin/data` itself stays the website page.
4. Open `/admin/data`, sign in as `admin` / `admin`, and confirm the overview
   shows counts, the approvals queue lists pending packets and the database view
   lists rows.
5. Change the password in the Account section and confirm the seeded password
   no longer signs in.
6. Edit a disposable synthetic row, then confirm the change in the customer or
   worker flow that reads it.
7. Remove the flag when the preview is no longer supervised.
