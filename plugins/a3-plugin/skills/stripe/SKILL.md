---
name: stripe
description: A3's Stripe integration (stripe 15.12 in functions, @stripe/stripe-js 8 in the app) — the createHttpApp REST endpoints in functions/src/https/stripe, membership/group checkout callables, the stripeEvents webhook, Connect accounts and agent payouts (transfers on invoice.paid), commission reporting, and the Ember stripe/* adapters, serializer and Elements components that consume them
version: 0.2.0
---

# Stripe in A3

Stripe does four jobs in A3:

1. **Agent service orders**: business cards, logo designs, mailers, Medicare kits, seminar kits and postcards are paid through Stripe Checkout (`routes/authenticated/services/*`).
2. **TMA client memberships**: subscriptions billed to the contact's own customer (`clients.stripeCustomer`), or to the employer's customer (`groups.stripeCustomer`) for group plans.
3. **Agent payouts**: agents get Connect accounts (`users.stripeAccount`). When a membership invoice is paid, the webhook sends the agent a `stripe.transfers.create`, plus a referral slice when another agent referred the contact.
4. **Commission reporting**: `app/routes/tma/stripe.ts` and `app/routes/tma-admin/agents/agent/stripe.ts` (rendered by `components/tma/stripe-page.gts`) read `stripeCommissions`, `stripePayouts`, `stripeTransfers` and `stripeBalances`.

## How to use this skill

This file is an index. Read only the reference file your task needs.

| File | Covers |
|------|--------|
| `reference/01-endpoints-and-frontend-wiring.md` | Every `https/stripe/*` export (routes, auth), plus how `stripe/*` Ember models reach them (adapter → `pathForType` → serializer) |
| `reference/02-connect-and-payouts.md` | Connect account creation, account links, login links, `account.updated`, transfers on `invoice.paid`, referral slices, commissions endpoints |
| `reference/03-checkout-and-memberships.md` | Order Checkout, membership checkout callables, group plans on the employer's card, payment-update setup sessions, pURL PaymentIntents, frontend Elements |
| `reference/04-webhook-events.md` | `https/stripe/events.ts`: signature check, `dispatch` switch, the events handled, idempotency, test seams |
| `reference/05-helpers-and-tests.md` | One line per `utils/stripe-*.ts`, `utils/tma-*.ts` and `utils/membership*.ts` helper, plus the Stripe tests |

`a3/docs/stripe.md` is useful for business context (tiers, policy-number derivation), but parts of it are stale. Its webhook table and "Known Issues" list predate the idempotency keys, the dispute/refund/setup-intent handlers and the tests. When it disagrees with the code, the code wins.

## The client: one instance, no options

```ts
// functions/src/utils/stripe.ts (entire file)
import Stripe from 'stripe';

export default new Stripe(process.env.STRIPE_SECRET_KEY!);
```

Import it as `import stripe from '../../utils/stripe.js';` (ESM, `.js` suffix) and never construct a second client. **Do not pass `apiVersion`.** stripe 15.12.0 pins `2024-04-10`, and its types accept only that literal. A3 passes no options.

The Stripe *account* runs on an older default API version. Comments in `handlePaidInvoice` (`events.ts`) note that the account stamps `billing_reason: 'subscription_update'` on a new subscription's first invoice. Webhook payloads can therefore differ from what the SDK types suggest. Read those comments before you branch on such fields.

## Firestore fields that hold Stripe ids

| Field | Written by | Notes |
|---|---|---|
| `users.stripeCustomer` | `firestore/users/create.ts` → `createStripeCustomer` (`customers.create({ email, description: uid })`) | Email kept in sync by `firestore/users/update.ts` → `updateStripeCustomer`. Self-editable by the agent, so it is not proof of ownership (see `mayActAsCustomer`) |
| `users.stripeAccount` | `POST stripeAccounts` (server-side, never the browser) | Connect account id |
| `users.tmaStripeSetupNotifiedAt` | webhook `account.updated` | One-time "setup finished" marker |
| `clients.stripeCustomer` | Admin SDK only (`https/tma-memberships/_shared.ts` `ensureStripeCustomer`, `client-form-recipients/submit.ts`) | `firestore.rules` keeps it immutable from the browser |
| `groups.stripeCustomer` | `utils/group-access.ts` `ensureGroupCustomer` (called from `https/groups/customer.ts`) | Employer's customer for group plans; immutable from the browser |
| `enrollments.stripeSubscription` | webhook membership provisioning | How subscription events find the enrollment |
| `<order>.checkoutSession` | frontend after `checkoutSession.save()` | Webhook marks the order `paid` by this id |

There is no `stripeCustomerId`, `firebaseUid` or `organizationId` anywhere.

## Metadata actually written

| Object | Metadata | Where |
|---|---|---|
| Connect account | `{ user: authUser.id }` | `https/stripe/accounts.ts` |
| Group-plan subscription | `{ client_id, group_id, group, method }` | `utils/tma-group-membership.ts` |
| TMA membership Checkout Session | `{ membershipTypeIntent, source: 'agent', audience }` | `https/tma-memberships/_shared.ts` |
| Group card / payment-update setup sessions | `{ source, group, area }` / `paymentUpdateMetadata(...)` | `https/groups/customer.ts`, `utils/tma-payment-update.ts` |
| Payout transfers | `{ clientId, invoiceId, subscriptionId?, [PAYOUT_ROLE_KEY]? }` + `transfer_group: client_<id>` | `events.ts` (`buildClientTransferGroup`) |

The webhook resolves the contact from `subscription.metadata.client_id` first, then by customer. For that reason `POST stripeSubscriptions` **rejects** caller-supplied `client_id`/`group_id` metadata, so a browser can never choose who gets enrolled.

## Idempotency keys in use

| Key | Call |
|---|---|
| `transfer_${invoice.id}` / `transfer_${invoice.id}_referrer` | agent payout and referral transfer (`events.ts`), backed by marker docs in the server-only `stripePayoutAlerts` collection |
| `ms-${clientId}-${type}-${attempt}` | `https_memberships_checkout_sessions` |
| `ms-agent-${audience}-${clientId}-${type}-${attempt}` | agent/recipient membership Checkout (`_shared.ts`) |
| `grp-ms-${clientId}-${type}-${attempt}` | group-plan subscription |
| `grp-card-${groupId}-${area}-${attempt}`, `pmu-${clientId}-${subscriptionId}-${attempt}` | setup-mode sessions |
| `cust-${clientId}` / `grp-cust-${groupId}` | contact / employer customer creation |

`attempt` is a caller-supplied token, validated as `^[A-Za-z0-9-]{1,64}$`, so a deliberate retry gets a fresh key. Follow this pattern for any new call that creates money movement, customers, sessions or subscriptions.

## Money movement: separate charges and transfers

Membership payments land on the platform account. `invoice.paid` → `handlePaidInvoice` computes the payout from `MEMBERSHIP_CATALOG` (`utils/membership.ts`), then calls `stripe.transfers.create({ amount, currency, destination: user.stripeAccount, transfer_group, metadata }, { idempotencyKey })`. A3 has no `application_fee_amount`, `transfer_data` or `on_behalf_of` anywhere. Don't introduce destination charges. Details: `reference/02`.

## Rules for new Stripe work

- **Callable or REST?** For new membership/TMA work, use `onCall<Req, Res>` + `HttpsError` (export `https_<dir>_<file>`, called with `httpsCallable(getFunctions(), 'https_…')`). Add a `createHttpApp` route under `https/stripe/` only when an Ember `stripe/*` model needs it. The export name must be the camelCase plural that `FirebaseAdapter.pathForType` produces (`stripe/payout` → `stripePayouts`). See `reference/01`.
- **Authorize with the existing helpers**: `mayActAsCustomer` before billing a customer, `isKnownConnectedAccount` before an admin reads a foreign `acct_`, `resolveTargetUser` for admin `?userId=` views. Files with `createHttpApp({ disableAuthentication: true })` must check `res.locals.authUser` themselves before any write.
- **Return URLs**: never pass a caller-supplied URL straight to Stripe. Callables take an enum (`returnTo: 'form' | 'tma'`, `area`) and build the URL from `CLIENT_ORIGIN`. REST routes validate with `isOwnURL` (`utils/own-url.ts`).
- **Errors**: REST routes call `captureException(error)` and then `res.sendStatus(HttpStatus.X)`. Callables throw `HttpsError`. A3 does not map Stripe error classes to statuses.
- **Webhook changes**: add a `case` to `dispatch` in `events.ts` and make the handler safe under redelivery. Unknown event types must keep returning 200. See `reference/04`.
- **Register** every new function in `functions/src/index.ts`, and every new test in `functions/src/tests/index.ts`. Tests run in CI (`pnpm test:functions`); never run them locally.

## Environment variables (names only)

Backend (`functions/.env*`): `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `CLIENT_ORIGIN`, `TAIA_CARRIER_ID`, `TMA_PRODUCT_ID`, the membership product ids `STRIPE_MEMBERSHIP_<TIER>_<INDIVIDUAL|COUPLE|GROUP>[_P65]_PRODUCT_ID` (and `STRIPE_MEMBERSHIP_FIRST_TIME_PRODUCT_ID`), the order product ids `STRIPE_{BUSINESS_CARD,LOGO_DESIGN,MAILER,MEDICARE_KIT,POSTCARD,SEMINAR_KIT}_PRODUCT_ID`, and `STRIPE_JOURNEY_{SELF,AUTO}_PRICE_ID`. `utils/membership.ts` maps tiers to these names via `productIdEnv`.

Frontend (`config/environment.js`): `ENV.stripe.publishableKey`, `ENV.stripe.prices.*` (per-product price ids), `ENV.stripe.pricingTables.*` (for `<stripe-pricing-table>`; the script is loaded in `index.html`).

Name the variables, never copy their values.

## Related skills

`express-http` (the `createHttpApp` middleware), `cloud-functions` (naming, registration, deploy flow), `ember-data-warp-drive` (the `stripe/*` models).
