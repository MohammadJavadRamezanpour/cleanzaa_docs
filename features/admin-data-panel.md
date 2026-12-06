# Preview operator data panel

## Purpose and scope

The panel gives the demo operator one screen and one API for reading and
changing rows in the synthetic database. It answers the practical question the
demo creates: when a customer, worker or request is stuck, an operator needs to
inspect and correct the actual row instead of re-running migrations or writing
SQL against the staging host.

It is a database tool, not a new business feature. It implements no domain
rule: the reflected schema and its constraints stay authoritative, and every
constraint failure is reported to the operator rather than worked around. It
creates no order events, payment state, dispatch, notification or audit record.
It is closed by default and must never be enabled for real customer, worker,
identity, payment or address data.

Non-goals: an admin product, per-row permissions, a query console, CSV import or
export, bulk edits, an audit trail of operator changes, and any use in
`production`.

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
- The panel hides `alembic_version`, `admin_users` and `admin_sessions` from the
  table list, so password and token hashes are not browsable. The
  `0022_admin_login` migration creates the two account tables and seeds the demo
  operator.
- The screen keeps the mobile frame (440px) below 900px and widens to 1180px
  above it, with wider padding, a wider table and single-row action buttons, so
  the operator gets a desktop-sized table without a separate admin application.
- Tables are picked from a left side panel listing every visible table with its
  row count, not from a drop-down. Above 900px the list is a sticky 250px column
  beside the rows; below 900px it collapses to a wrapping row of chips above
  them, so no horizontal scrolling is needed on a phone.
- The selected table, create mode and edited row key are reflected in the
  `/admin/data` query string (`table`, `mode`, `key`), so each table and
  edit/add action has a shareable URL.
- The Account panel links to `/admin/reviews`, where the same operator session
  (username/password) can now approve or reject cleaners without the Auth0 MFA
  admin path.

## Verification

From `back/`:

```text
.venv/bin/pytest -q tests/test_admin_data_api.py tests/test_admin_login_api.py
.venv/bin/pytest -q
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/mypy app
.venv/bin/python -m scripts.export_openapi --check
```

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

`front/tests/admin-auth-api.test.ts` checks the login body, the `X-Admin-Token`
header on signed-in calls, the retained same-origin credentials and the error
mapping; `front/tests/admin-data-api.test.ts` checks that header, the retained
credentials, paging parameters and the create, update and delete request shapes.

## Rollout

1. Deploy the API, which applies the `0022_admin_login` migration, then the
   website.
2. Set `ADMIN_DATA_PANEL_ENABLED=true` in the protected preview only.
3. Open `/admin/data`, sign in as `admin` / `admin`, and confirm a table lists
   rows.
4. Change the password in the Account section and confirm the seeded password
   no longer signs in.
5. Edit a disposable synthetic row, then confirm the change in the customer or
   worker flow that reads it.
6. Remove the flag when the preview is no longer supervised.
