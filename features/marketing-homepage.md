# Marketing homepage visual refresh

## Purpose and scope

The home route (`/`) presents Cleanzza's Ferrara home-cleaning preview in a
mobile app layout. It follows the phone screen of the approved design
reference: teal, navy, white, and pale mint colours, the Plus Jakarta Sans
typeface, a hero with a decorative cleaning scene, a stacked booking card,
four benefit icons, service cards, a three-step explanation, and the sign-in
entry. The same teal and navy palette is applied to every customer, worker,
and reviewer screen.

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

- The header shows the Cleanzza logo and a menu button. The menu links to the
  home page, services, how it works, and pricing (the Ferrara service
  catalogue), contains the customer and worker space switcher, and offers
  **Accedi** (sign-in) and **Prenota** (booking) shortcuts. It closes after a
  link is chosen, on Escape, or when the visitor taps outside it.
- A fixed bottom tab bar is shown on customer and worker screens. Customer
  tabs are Home (`/`), Servizi (`/services`), Prenota (`/book` when the demo
  booking flags allow it, otherwise `/services`), and Account (`/#account`).
  Worker tabs are Home (`/worker`), Richieste (`/worker/requests`, demo only),
  Servizi (`/services`), and Cliente (`/`). The tab for the current path is
  marked as the current page.
- The booking card shows Where (Ferrara), When (choose a date), and Duration
  (1 to 8 hours, matching the launch catalogue) rows and a **Cerca** button.
  Every row and the button open the booking page (or the service catalogue
  when the demo booking flags are off). The card does not collect a search
  query or create a request; date and duration are chosen on the booking
  page.
- Benefit icons read Solo test, Veloce, Nessun addebito, and Più tempo.
- The sign-in card retains the existing customer phone-code flow. In demo
  mode, it continues to use test numbers and displays the generated code
  without sending an SMS.
- The test-preview action appears only when the existing demo feature flags
  allow it. It starts the existing synthetic customer session.
- Service cards link to the current catalogue, demo booking, saved request
  history, and sign-in entry.
- The three-step section describes choosing service, date, and duration,
  choosing a test professional, and finding the request in the account.
- CSS artwork is decorative and requires no remote image or third-party asset.

## Demo and safety boundaries

The page describes a preview for Ferrara Home Cleaning. Example pricing and
requests remain synthetic. Visitor-facing preview messaging continues to state
that no cleaner is dispatched, no service is booked, and no card is charged.
The page must not imply that workers are verified, a real appointment is
available, or a booking is accepted.

## Accessibility and responsive behavior

Navigation uses semantic links and named regions. The menu is a native
disclosure (`details`/`summary`) with an accessible name. The cleaning-scene
artwork is decorative; key instructions and destinations are available as
text. Every screen uses the single mobile column (at most 440 px wide); wider
screens centre that column instead of switching to a desktop layout.
Reduced-motion preferences are respected by the shared stylesheet.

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
