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
  enable it outside `local` and `demo`, and refuses an enabled panel without the
  existing reviewer key of at least 32 characters.
- Every request must carry `X-Preview-Reviewer-Key` equal to
  `WORKER_VERIFICATION_REVIEWER_KEY`. The comparison is constant time. A
  missing or wrong key returns `401`; a disabled panel or unconfigured key
  returns `503`.
- A supplied `Origin` header must be an allowed origin, using the existing
  origin check. Browser clients send `X-Preview-Reviewer-Key` and omit cookies;
  no phone session or CSRF token is involved.
- The reverse proxy access gate still applies: the panel is only reachable
  behind the protected preview, and reviewers obtain the key out of band.

This gate is deliberately narrower than the Auth0 MFA admin path in
[ADR 0005](../adr/0005-admin-managed-mfa.md): the panel is a demo-only tool, so
it uses the same preview key as the verification queues instead of adding a
second administrator identity model.

## API

All routes live under `/admin/data`, require the operator key, and return
`Cache-Control: no-store`.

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
| `401` | Missing or wrong operator key |
| `403` | Disallowed `Origin` |
| `404` | Unknown table, hidden table, unknown row, or no row matched the key |
| `409` | Unique, foreign-key or check constraint rejected the write |
| `422` | Malformed table name, unknown column, primary-key change, incomplete key, or a value that cannot be converted |
| `503` | Panel disabled, reviewer key unconfigured, or no database session |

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
- This feature adds no migration and changes no existing table.

## Verification

From `back/`:

```text
.venv/bin/pytest -q tests/test_admin_data_api.py
.venv/bin/pytest -q
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/mypy app
.venv/bin/python -m scripts.export_openapi --check
```

The integration test opens the panel with the key, rejects a missing or wrong
key, rejects a disabled panel, lists reflected tables without the migration
table, reads composite-key metadata, creates, updates and deletes a user row,
and proves that a duplicate phone, an unknown column, a primary-key change, an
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

`front/tests/admin-data-api.test.ts` checks the operator header, cookie omission,
paging parameters and the create, update and delete request shapes.

## Rollout

1. Apply no migration; deploy the API, then the website.
2. Set `ADMIN_DATA_PANEL_ENABLED=true` in the protected preview only, alongside
   the existing reviewer key.
3. Open `/admin/data`, enter the operator key, and confirm a table lists rows.
4. Edit a disposable synthetic row, then confirm the change in the customer or
   worker flow that reads it.
5. Remove the flag when the preview is no longer supervised.
