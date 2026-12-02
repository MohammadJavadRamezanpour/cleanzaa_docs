# Marketing homepage visual refresh

## Purpose and scope

The home route (`/`) presents Cleanzza's Ferrara home-cleaning preview in a
responsive, customer-facing layout. It uses the teal, navy, white, and pale
mint visual language from the approved design reference, with a responsive
service hero, sign-in entry, service links, preview information, and a short
three-step explanation.

The existing customer phone sign-in, profile, terms, referral, and synthetic
booking flows remain the sources of behavior. The refresh introduces no API,
database, or authentication contract changes.

## Italian localization

The website interface is presented in Italian across the customer landing,
service catalogue, booking and request history, customer account and document
verification, worker registration and profile, worker requests, and reviewer
screens. Page metadata, accessible labels, validation and error messages,
dynamic service and pricing labels, and date/time formatting are localized as
well. The document language is declared as `it`. API codes, enum values, and
request contracts remain unchanged; the frontend translates those values only
when displaying them. Terms-of-service documents remain the separately
configured published documents linked from the account screens.

## User-visible behavior

- The Italian header links to the home page, services, how it works, and
  pricing (the Ferrara service catalogue); customer and worker spaces remain
  available.
- The hero identifies Ferrara and Home Cleaning and links to the existing
  service catalogue. It does not collect a search query or create a request.
- The sign-in card retains the existing customer phone-code flow. In demo
  mode, it continues to use test numbers and displays the generated code
  without sending an SMS.
- The test-preview action appears only when the existing demo feature flags
  allow it. It starts the existing synthetic customer session.
- Service cards link to the current catalogue, demo booking, or sign-in entry.
- The three-step section describes only catalogue exploration, saving an
  example request, and reviewing it in history.
- CSS artwork is decorative and requires no remote image or third-party asset.

## Demo and safety boundaries

The page describes a preview for Ferrara Home Cleaning. Example pricing and
requests remain synthetic. Visitor-facing preview messaging continues to state
that no cleaner is dispatched, no service is booked, and no card is charged.
The page must not imply that workers are verified, a real appointment is
available, or a booking is accepted.

## Accessibility and responsive behavior

Navigation uses semantic links and named regions. The cleaning-scene artwork is
decorative; key instructions and destinations are available as text. The
layout reflows from a two-column desktop hero and content grid to stacked
mobile sections, with reduced-motion preferences respected by the shared
stylesheet.

## Verification

From the frontend repository, run the canonical commands:

```sh
npm run lint
npm run format:check
npm run typecheck
npm run contract:check
npm run build
```

No API or generated-client changes are required.
