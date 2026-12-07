# Live launch plan: Ferrara home-cleaning pilot

**Status:** Draft release plan, 2026-12-07, for owner review. It schedules the work
that [ADR 0009](../adr/0009-phase-1-demo-target.md) says must happen before real
use. It approves nothing by itself. Every gate in the
[external approval record](phase-1-external-approval-record.md) stays `Pending`
until written evidence exists. Durations are planning estimates, not
commitments. External reply times drive the schedule, and the estimates must be
revised once advisers and Stripe answer.

## 1. What "live" means here

The first live release is a **closed paid pilot in the Comune di Ferrara, Home
Cleaning only** ([ADR 0010](../adr/0010-ferrara-home-cleaning-pilot.md)):

- real customers book a real cleaning at a real address and pay by card
- real, vetted professionals accept jobs and are paid their share
- Cleanzza keeps its commission, issues the required fiscal documents and runs
  support while jobs are active

It starts invite-only, with a small group of customers and a handful of
professionals, and only becomes public once the pilot has run cleanly (stage 5).
Cash, wallets, referral rewards, other cities and other services stay out of
scope ([ADR 0008](../adr/0008-phase-1-boundaries-and-support.md)).

### The preview banner

The "preview only" banner is shown by builds made with
`NEXT_PUBLIC_DEMO_AUTH_ENABLED=true`, which the staging deploy always uses. The
plan does not edit the banner away on staging. Instead, a separate production
environment is built without the demo flags, so production has no banner, no
on-screen test codes, no fake payments and no demo operator panel. Staging
stays the demo and rehearsal environment. Removing the banner from the
demo while it still simulates bookings would tell visitors that a fake booking
is real.

## 2. Where the product stands

| Area | Today (synthetic demo) | Needed for the live pilot |
| --- | --- | --- |
| Sign-in | Phone code shown on screen. A Twilio (Ireland) SMS adapter exists but is not configured. | Twilio contract and credentials, sender ID, abuse limits verified in production. |
| Terms and privacy | Versioned acceptance for customers and workers exists, pointing at placeholder documents. | Lawyer-approved terms, privacy notice, cookie notice and company details pages, published at stable HTTPS URLs. |
| Professional onboarding | Profile, work profile, pricing level and rate (Starter €18–21 … Premium €31–35), practice-image document check, operator approval. | Real identity and work-eligibility check, the fiscal self-declaration and review from the founder brief, an adviser-approved eligibility matrix, and a decision on what evidence is stored (section 5, decision 7). |
| Customer onboarding | Profile, practice-image document check. | Whatever customer verification the lawyer requires, possibly none beyond the phone number. |
| Quote and price | `ferrara-demo-v1` example base, 15% simulated split, tax unknown, `acceptance_ready: false`. | Adviser-approved tax-inclusive customer total, VAT per supply, rounding, immutable accepted snapshot. |
| Orders | The `orders` table only allows `DRAFT`. Requests and acceptance live in the separate `demo_bookings` table. | Real order lifecycle from [ADR 0007](../adr/0007-phase-1-fulfillment-states.md): requested, accepted, on the way, in progress, completed, confirmed, plus cancellation, no-show and failure. |
| Matching | Demo inbox: one-at-a-time cards, one accepting worker, overlap check. | Same rules on real orders, plus offer expiry and an operating cutoff for unassigned jobs. |
| Service evidence | None. | Before and after photos in private EU storage under [ADR 0002](../adr/0002-phase-1-personal-data.md), if the pilot keeps them (decision 8). |
| Payments | Fake capture, refund and payout outcomes. | Stripe card authorization, capture after confirmation, Connect transfer to the professional, refunds, signed webhooks, reconciliation. |
| Paying professionals | Operator panel totals synthetic worker shares; no "paid" record. | Payout ledger driven by Stripe transfers, with paid, held and reversed states visible to the operator and the professional. |
| Fiscal documents | None. | Invoices or receipts per the adviser's answer, likely through an e-invoicing (SdI) provider. |
| Notifications | None. | SMS (or email) for booking confirmed, worker assigned, on the way, completed, cancelled and refunded. |
| Support | Case intake API and audited admin read exist; no replies, no screen; off in production by configuration. | Case screens, replies and resolution, a named duty owner during every active job, escalation and fallback. |
| Admin | Demo operator panel (shared password, raw table edits, no audit, refused outside local/demo). Auth0 MFA reviewer path exists in code; no tenant. | Auth0 EU tenant with MFA for named admins, audited admin actions, the operator views (users, approvals, payouts) rebuilt on the audited admin path. |
| Hosting | One self-managed staging server behind a shared password, database on the same server. | Separate production environment in the EU: managed PostgreSQL with point-in-time recovery, separate secrets, uptime and error alerts, a tested restore ([backup-restore](backup-restore.md)). |
| Data rights | None. | Export and deletion requests, retention jobs for evidence and financial records. |

## 3. Workstreams

### A. Company, tax and legal (owner with advisers)

1. Confirm the operating entity: the company that contracts with customers and
   professionals, holds the Partita IVA, signs with Stripe and issues documents.
2. Send the commercialista and lawyer the existing
   [review checklist](italy-tax-stripe-review-checklist.md) and the founder brief.
   It already lists every question: supplier and fee recipient, VAT per supply,
   final price and rounding examples, invoice issuers and SdI, professional
   eligibility matrix, worker independence, consumer cancellation rights, DAC7
   and other reporting, refunds and chargebacks.
3. Lawyer: customer and professional terms, privacy notice and records of
   processing, a data protection impact assessment for identity documents and
   service photos, cookie notice, and the company details the site must show.
4. Insurance: liability cover for damage or injury in customers' homes, and
   whether professionals must hold their own.
5. Record each answer as a non-sensitive reference in the approval record.

### B. Stripe (owner, then engineering)

1. Open the Stripe account for the operating entity in Italy.
2. Ask Stripe's team the account-specific questions in the checklist:
   manual capture timing and authorization lifetime, Connect account type for
   professionals, transfers after capture, refunds and reversals, liability.
3. Engineering prototypes the whole flow in Stripe test mode on staging while
   the review runs, so only configuration changes once Stripe answers.

### C. Engineering

Grouped by what each piece waits for:

**Can start now (no outside answer needed)**

- Production environment, managed database, secrets, alerts, restore drill.
- Real order lifecycle and history per ADR 0007, replacing `demo_bookings` for
  live data, with offer expiry and the unassigned-job cutoff.
- Notifications through the existing Twilio adapter.
- Support case screens, replies and resolution workflow.
- Auth0 EU tenant, admin MFA, and an audit trail for admin actions; move the
  operator users/approvals/payouts views onto that path.
- Stripe test-mode integration: authorization, capture, transfer, refund,
  webhooks, reconciliation report.
- Data export and deletion requests.

**Waits for the commercialista and lawyer**

- Tax-inclusive quote and accepted snapshot (`acceptance_ready: true`).
- Fiscal documents and the SdI provider integration.
- Professional fiscal self-declaration, eligibility review and evidence rules.
- Final terms, privacy and consent copy in the product.

**Waits for Stripe's written answer**

- Live keys, capture window, Connect onboarding for professionals, payout
  schedule, dispute handling.

Every slice follows the [development rules](../development_rules.md): tests
first, PostgreSQL integration tests for money and state, OpenAPI and feature
documents in the same change.

### D. Operations (owner)

1. Name the duty owner and coverage hours. For the pilot, only offer booking
   slots inside those hours.
2. Write runbooks: no-show, damage or complaint, refund, payment failure,
   safety incident (always pointing to local emergency services first).
3. Recruit and interview the first Ferrara professionals; agree how levels and
   rates are assigned.
4. Pick the pilot customers and how they are invited.
5. Rehearse an urgent case end to end before the first paid job.

## 4. Stages and estimates

| Stage | What happens | Exit criteria | Estimate |
| --- | --- | --- | --- |
| 0. Decisions | Owner answers section 5; advisers and Stripe engaged with the checklist. | Entity confirmed, advisers engaged, Stripe account opened, hosting chosen. | 1–2 weeks |
| 1. Build what is unblocked | Workstream C "can start now", in parallel with adviser and Stripe reviews. | Production environment up with demo flags off; order lifecycle, notifications, support screens, Auth0 admin and Stripe test mode working on staging. | 4–6 weeks |
| 2. Build what the answers unlock | Tax-inclusive quotes, fiscal documents, eligibility review, final copy, live Stripe configuration. | Every row of the approval record has a written reference. | 2–4 weeks after the answers arrive |
| 3. Rehearsal | Full journey on staging with Stripe test mode: book, assign, complete, confirm, pay out, refund, dispute, failed payment, no-show. Security review, restore drill, support rehearsal. | Signed go/no-go by the owner. | 1–2 weeks |
| 4. Closed paid pilot | Production, invite-only: for example 3–5 professionals and 10–20 customers, booking only during duty hours. | A few weeks of jobs with payouts reconciled to Stripe, fiscal documents issued correctly, no unresolved incidents. | 4+ weeks |
| 5. Open pilot | Remove the invite gate, publish, start marketing in Ferrara. | Owner decision based on pilot results. | — |

The critical path is usually the commercialista's written answers. Quote
acceptance, fiscal documents and live payments cannot be finished without them.
If the reviews start in week 1 and take about six weeks, a closed pilot is
realistic around **10–14 weeks** from now. A slower review moves the date one
for one.

## 5. Decisions the owner needs to make now

| # | Decision | Recommendation |
| --- | --- | --- |
| 1 | Which company is the operator? | Settle this first; Stripe, terms and invoices all depend on it. |
| 2 | Which commercialista and lawyer? | Engage both now and send the existing checklist, so the questions are not re-explained. |
| 3 | Production hosting | EU managed hosting with managed PostgreSQL and point-in-time recovery, separate from the staging server. Keep the stack as is (Next.js plus a FastAPI container); no new architecture is needed. |
| 4 | Hourly levels and rates | Confirm the implemented Starter €18–21, Standard €22–25, Expert €26–30, Premium €31–35 bands or set new ones, and decide who assigns a level. |
| 5 | Pilot size and hours | Invite-only, 3–5 professionals, 10–20 customers, booking only while a named duty owner is on call. |
| 6 | Confirmation window | When a job auto-escalates to support if the customer does not confirm (the brief proposes 60 minutes with a 30-minute reminder). |
| 7 | Identity evidence | Let Stripe Connect onboarding do identity and bank checks for professionals, and store our own copy of ID documents only if the lawyer says we must. This shrinks the personal-data burden in ADR 0002. |
| 8 | Before and after photos | Leave them out of the first pilot unless the lawyer or insurer requires them; they add storage, retention and access rules. |
| 9 | Payout timing | Pay each professional after customer confirmation, via Stripe's payout schedule, rather than building manual batches. |

## 6. Risks

- **Advisers change the model.** If the supplier or VAT answer differs from the
  founder brief, quotes, documents and payment configuration change. Building
  the unblocked work first limits the rework.
- **Stripe declines manual capture or the Connect setup.** Fallback: charge at
  booking and refund on cancellation. That still needs Stripe's written OK.
- **Too few professionals in Ferrara.** Recruit before opening customer
  invites, and cap bookings to available supply.
- **Support coverage.** With one duty owner, limit booking hours rather than
  promise more than can be staffed.
- **Demo code reaching production.** Production must reject every demo flag at
  start-up, as the settings already do for the operator panel and booking demo.
  Add a deployment check that fails if a demo flag is set.

## 7. Go/no-go checklist for the first paid job

- [ ] Operating entity confirmed and recorded.
- [ ] Commercialista and lawyer written answers recorded in the approval record.
- [ ] Stripe written answer recorded; live keys only in the production secret store.
- [ ] Terms, privacy and cookie notices published and versioned in the product.
- [ ] Production environment separate from staging; restore drill passed;
      alerts reach a person.
- [ ] Every demo flag off in production; no banner, test codes or demo panel.
- [ ] Full journey rehearsed on staging, including refund, dispute and failed payment.
- [ ] Fiscal documents produced correctly in rehearsal.
- [ ] Duty owner, hours, escalation and fallback named; urgent case rehearsed.
- [ ] Insurance in place.
- [ ] Owner signs the go/no-go in the approval record.

## Related documents

- [External approval record](phase-1-external-approval-record.md)
- [Italy tax and Stripe review checklist](italy-tax-stripe-review-checklist.md)
- [Ferrara pilot decision matrix](ferrara-pilot-decision-matrix.md)
- [Phase 1 working assumptions](phase-1-working-assumptions.md)
- [Technical architecture, section 46](../technical_architecture.md)
