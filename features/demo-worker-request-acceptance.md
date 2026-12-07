# Synthetic worker request inbox and acceptance

## Purpose and scope

In the controlled Ferrara demo, a signed-in worker can open `/worker/requests`, see synthetic Home Cleaning requests, and accept one. This adds a worker step to the [Phase 1 demo story](../phase_1_product_scope.md). It does not establish real professional eligibility, dispatch a worker, reserve real availability, or change the underlying order from `DRAFT`. The displayed amount is an example base before tax; fake capture remains separate from real funds.

## API and access

- `GET /demo/worker/requests` requires a session with the `CLEANER` role. It returns `{"items":[...]}` with at most 50 requests ordered by scheduled start and order ID. Each item has `order_id`, `status` (`REQUESTED` or `ACCEPTED`), `service_code` (`HOME_CLEANING`), `city` (`Ferrara`), offset-aware `scheduled_start`/`scheduled_end`, decimal-string `example_total`, and nullable `accepted_at`. The list includes future open requests and this worker's accepted requests. It exposes no street, house number, recipient name, or phone. It returns `401` without a session, `403` for a customer-only session, and `503` when the demo flag is off.
- `POST /demo/worker/requests/{order_id}/accept` requires the `CLEANER` session, a valid `X-CSRF-Token`, and an `Idempotency-Key` of 1–128 characters matching the existing retry-key pattern. It returns the accepted item with `status: ACCEPTED`. A retry by the same worker with the same key returns the same result. A missing request returns `404`; an unavailable, cancelled, past-start, already accepted, or schedule-overlapping request returns `409`. Missing/invalid headers return `422`; role/CSRF failures return `401`/`403`; disabled demo returns `503`. The API uses the standard error envelope and `Cache-Control: no-store`.

The backend owns this state. A PostgreSQL row lock permits only one accepting worker per request. A per-worker transaction advisory lock serializes that worker's accept attempts; overlapping accepted time windows are rejected. A `(worker_id, accept_key)` unique constraint prevents reuse of one key across requests. Any demo worker account can try the synthetic queue, regardless of pending real-world review status. This is a demo permission only; real work still requires approved eligibility and matching.

## Persistence and customer view

Migration `0018_demo_worker_acceptance` adds nullable accepted worker user ID, acceptance timestamp, and retry key to `demo_bookings`. Its check constraint permits `REQUESTED`, `ACCEPTED`, and `CANCELLED` only with matching fake payment and timestamp fields. Existing requests keep their prior state and become visible in the queue if their start is still future. Downgrade refuses to remove an accepted worker record. The customer history and detail APIs show `ACCEPTED` and `accepted_at` on the synthetic booking; the customer can still simulate cancellation before the scheduled start. Cancelled requests leave the worker inbox. No real order event, transfer, payout, or message is created.

The frontend worker page links to the **Test requests** inbox after worker sign-in. The inbox shows one open request card at a time with the service, Ferrara, scheduled time, duration, and example base amount before tax. Workers can swipe right or tap **Accept**, and swipe left or tap **Skip**. The explicit buttons are always available. Accept calls the existing API and advances the deck after the server confirms; accepted requests remain visible in the **Accepted test requests** section. Skip only hides a request in the current browser view; it does not change backend state or reserve the job, so other workers can still see it. **Undo last skip** restores that card; **Refresh requests** reloads the server list and clears local skips. A stale request response refreshes the deck. The UI confirms acceptance without claiming a real job or showing a customer address. A customer can simulate submission from a still-valid saved draft in `/orders`; an expired price requires a fresh draft in `/book`. The worker login uses the on-screen test code; no SMS is sent. Use synthetic addresses and identities only. The host preview remains access controlled, and the backend rejects the demo flag in production.

## Verification

Run the backend PostgreSQL tests, `alembic upgrade head`, `alembic check`, Ruff, mypy, and OpenAPI export check. The integration tests cover worker role access, a privacy-limited queue, retry, competing workers, overlapping schedules, customer status, and cancellation. Regenerate the frontend pinned OpenAPI client, then run its API and deck tests, lint, typecheck, contract check, format check, and production build with demo flags. Verify staging shows one open card at a time, that skip and undo affect only the browser view, and that server-confirmed acceptance advances the deck without real dispatch.

A customer request with a [selected worker and rate](worker-pricing-levels.md) appears only in that worker’s inbox. Other workers receive 404 on direct acceptance attempts. Untargeted requests use the shared demo queue.

With [worker verification](worker-document-verification.md) enabled, open requests require approved Ferrara verification. The backend returns 403 if an ineligible worker attempts to accept an available request. Previous accepted requests remain visible to the accepting worker.

## Job progress and customer confirmation

After acceptance the assigned worker moves the synthetic job through the [ADR 0007](../adr/0007-phase-1-fulfillment-states.md) steps, and the customer confirms the result.

| Step | Needs | Records | Status after |
| --- | --- | --- | --- |
| `START_TRAVEL` | `ACCEPTED` | `travel_started_at` | `ON_THE_WAY` |
| `CHECK_IN` | travel started | `arrived_at` | `ON_THE_WAY` |
| `BEFORE_PHOTO` | arrived | `before_photo_at` | `ON_THE_WAY` |
| `START_SERVICE` | before photo | `service_started_at` | `IN_PROGRESS` |
| `AFTER_PHOTO` | service started | `after_photo_at` | `IN_PROGRESS` |
| `FINISH` | after photo | `finished_at` | `WORKER_COMPLETED` |
| customer confirms | `WORKER_COMPLETED` | `confirmed_at` | `CONFIRMED` |

- `POST /demo/worker/requests/{order_id}/progress` takes `{"step": "…"}` with the `CLEANER` session and `X-CSRF-Token`, and returns the worker request item with every progress timestamp. Only the accepting worker can move the job; anyone else gets `404`. Repeating a step that is already recorded returns the job unchanged, so a retried request is safe without an idempotency key. A step out of order, or on a cancelled job, returns `409`. An unknown step or extra field returns `422`.
- `POST /customers/me/orders/{order_id}/demo-confirm` uses the `CUSTOMER` session and `X-CSRF-Token`. It moves `WORKER_COMPLETED` to `CONFIRMED`, and repeating it returns the same booking. Another customer's order returns `404`; confirming before the worker finishes returns `409`.
- The customer can still cancel while the worker is travelling, as ADR 0007 allows before the service starts. Once `service_started_at` is set, cancellation returns `409`.
- The photos are simulated: the steps record a timestamp only, and no image is taken, uploaded or stored. The demo does not tie steps to the scheduled time, so a reviewer can run the whole journey at once. A real release must add the photo capture, private storage and the timing rules.
- The inbox now also lists the worker's own jobs in every assigned state, and schedule overlap checks cover all of them. Customer history, order detail and the order summary's `demo_status` show the new statuses and timestamps (`travel_started_at`, `arrived_at`, `service_started_at`, `finished_at`, `confirmed_at`).
- Migration `0023_demo_job_progress` adds the seven nullable timestamps and replaces the booking state check with one that ties status, payment, cancellation, acceptance and step order together. A job cannot be cancelled once service has started. Downgrade refuses while any job has progress.
- The operator panel's payouts count a job as payable only after customer confirmation ([admin data panel](admin-data-panel.md)).

The worker page shows each of the worker's jobs as a card with the six steps ticked off and one button for the next step. The customer's order detail shows the current status and, once the worker finishes, a **Confirm the job was done** button.

Verification: `tests/test_booking_demo.py` runs the full journey through the API, including out-of-order steps, retries, another worker, a missing CSRF token, cancellation while travelling and after the start, a stranger confirming, and the worker's job list. `front/tests/demo-job.test.ts` checks the next-step logic, labels, cancellation rule and request shapes.

## Ratings and worker earnings

- `POST /customers/me/orders/{order_id}/demo-rating` takes `{"rating": 1–5, "comment": "…"}` with the `CUSTOMER` session and `X-CSRF-Token`. The rating is a strict integer; the comment is optional, at most 500 characters, trimmed, and stored as `null` when blank. Only a `CONFIRMED` job can be rated (`409` otherwise), once: sending the same rating and comment again returns the stored rating, and any different rating returns `409` because ratings cannot be edited, as [architecture section 23](../technical_architecture.md) requires. Another customer's order returns `404`; unknown fields or out-of-range values return `422`.
- The customer booking snapshot carries `rating`, `rating_comment` and `rated_at`. The worker's request items carry the star `rating` only, not the comment, and `worker_amount`: the worker's share frozen in the quote snapshot (the example total minus the platform share).
- Migration `0024_demo_ratings` adds the three nullable rating columns to `demo_bookings`, with a check that a rating exists only on a confirmed job, between 1 and 5, with its timestamp. Downgrade refuses while ratings exist. Ratings live on the synthetic booking so demo data stays separate from the live `ratings` table the architecture describes.
- The worker page shows simulated earnings above the jobs: the sum of `worker_amount` for confirmed jobs, and for jobs still running or waiting for confirmation. It adds up server-provided amounts in cents and covers the jobs in the inbox response (at most 50). Each job card shows the worker's share, and a rated job shows its stars.
- The customer's order detail offers a five-star rating with an optional comment once the job is confirmed, then shows the submitted rating.
- The operator panel's payouts show each job's rating and comment and each cleaner's average ([admin data panel](admin-data-panel.md)).

Verification: `tests/test_booking_demo.py` covers rating before confirmation, invalid values, a missing CSRF token, success with a trimmed comment, an identical retry, a refused change, a stranger, and the worker's view (stars without comment, worker share). `front/tests/demo-job.test.ts` checks the earnings sums and the rating request body.
