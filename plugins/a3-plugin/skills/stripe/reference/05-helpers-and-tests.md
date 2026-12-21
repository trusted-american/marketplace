# Stripe helpers and tests

All helper paths are relative to `functions/src/utils/`. Search for an existing helper before writing a new one. Most of these encode a lesson that cost money once; the doc comments explain it.

## Access control

| File | Exports | Use |
|---|---|---|
| `stripe-customer-access.ts` | `mayActAsCustomer(authUser, customer)`, `customerIdOf` | Gate before billing a customer (Checkout Session, subscription). Admins: yes. Others: only when their `users.stripeCustomer` names it, no other user claims it, and no `clients`/`groups` doc claims it |
| `stripe-accounts.ts` | `isKnownConnectedAccount(acct)`, `resolveTargetUser(authUser, userId)` | Refuse arbitrary `acct_` ids; let admins view another agent via `?userId=` (returns `{ status }` or `{ user }`) |
| `stripe-subscription-client.ts` | `findSubscriptionClient`, `ownsSubscriptionContact` | Map a subscription to its contact (`metadata.client_id`, then customer), mirroring `resolveClientDoc` in `events.ts` |
| `own-url.ts` | `isOwnURL(url)` | Return URLs must be on the `CLIENT_ORIGIN` host, this project's Firebase Hosting domains, or localhost |

## Shaping data for the browser

| File | Exports | Use |
|---|---|---|
| `stripe-subscription-wire.ts` | `SUBSCRIPTION_WIRE_EXPAND`, `subscriptionForWire` | Pass the expand list to every retrieve/update whose result goes to the client, then trim the payment method to type, card brand, bank name and last-4. `stripeSubscriptions` is reachable without auth, so never widen this |
| `stripe-transfer-group.ts` | `buildClientTransferGroup`, `parseClientTransferGroup` | `client_<id>` encoding. Mirrored in `app/utils/stripe-transfer-group.ts` |
| `stripe-transfer-client.ts` | `clientIdForTransfer`, `parseClientDescription` | Contact for a transfer from `transfer_group`, metadata, **or** the description (older payouts carry only the description). Mirrored in `app/utils/stripe-transfer-client.ts` |

## Payout and commission reporting

| File | Exports | Use |
|---|---|---|
| `tma-commissions.ts` | `reconcileCommissions`, `expectedPayoutForInvoice`, `expectedReferralForInvoice`, `payoutsActivatedAt` | Commission checklist: what each paid invoice should have paid versus the transfers found |
| `stripe-client-transfers.ts` | `listTransfersForClient` | Transfers for one contact, within the subscription's time window |
| `stripe-payout-transfers.ts` | `listTransfersForPayout` | Transfers settled by one bank payout, with rate-limited expansion |
| `stripe-transfer-deposit.ts` | `findTransferDeposit` | Which bank payout carried a transfer |
| `stripe-payout-summary.ts` | `summarizePayouts`, `summarizeAccountPayouts` | Lifetime-paid / in-transit totals |
| `stripe-bank-payouts.ts` | `loadBankPayouts`, `withRetry` | Bank payouts with their transactions, for the export |
| `stripe-commissions-export.ts` | `flattenCommissionRows`, `linkTransfersToBankPayouts`, `traceUnclaimedTransfers`, `COMMISSION_EXPORT_COLUMNS` | Line-item commission export (one row per transfer) |
| `stripe-account-activity.ts` | `filterAccountActivity` | Non-payout account activity (adjustments, refunds, disputes, unclaimed transfers) |

## Membership domain

| File | Exports | Use |
|---|---|---|
| `membership.ts` | `MEMBERSHIP_CATALOG`, `membershipTypeForProductId`, `membershipTypeForPlan`, `membershipPriceForType`, `offersMembershipType`, `resolvePayoutForInvoice`, `splitPayoutForReferral`, `REFERRAL_PAYOUT_CENTS`, `PAYOUT_ROLE_KEY` | Tier catalog: product env name, display name, price, payout and auto-renew policy. Mirrored in `app/utils/membership.ts`, so change both in lock-step |
| `membership-contract.ts` | `resolveMembershipContractWritingNumber` | TAIA writing number stamped on a new membership enrollment |
| `tma-membership.ts` | `findCurrentMembershipEnrollment`, `findCoveringSpouseMembership`, `loadMembershipCoverage` | "Already covered?" guards that run before any checkout |
| `tma-group-membership.ts` | `loadGroupPurchase`, `purchaseGroupMembership`, `GROUP_PURCHASE_METHOD` | Group-plan subscription on the employer's card, with a purchase lock |
| `tma-payment-update.ts` | `PAYMENT_UPDATE_SOURCE`, `paymentUpdateMetadata`, `readPaymentUpdateMetadata`, `applySetupIntentToSubscription` | Setup-mode payment-method replacement, end to end |
| `tma-subscription-ended.ts` | `STATUS_REASON`, `endedForNonPayment`, `endedSubscriptionUpdate`, `endedSubscriptionNote` | Canonical `statusReason` strings (the frontend matches the exact values) and the close-out of an ended subscription |
| `tma-audit.ts` | `recordTmaEvent(level, title, message, context)` | Sentry audit trail for membership and payout events (not Firestore) |
| `group-access.ts` | `ensureGroupCustomer`, `resolveEmployer`, … | Employer customer creation (`grp-cust-${groupId}` key) and group lookups |

Related callable code shared across `https/tma-memberships/*` lives in `https/tma-memberships/_shared.ts` (`loadForAgent`, `mintAgentCheckoutSession`, `purchaseAgentGroupMembership`, `expireSession`, `clientOrigin`, `assertAttempt`).

## Tests (mocha + firebase-functions-test, on the emulators in CI)

- Endpoints and webhook: `functions/src/tests/https/stripe/`: `events-test.ts`, `renewal-chaos-test.ts`, `transfer-chaos-test.ts`, `commissions-test.ts`, `payouts-test.ts`, `transfers-test.ts`, `balances-test.ts`, `membership-contract-test.ts`.
- Callables: `tests/https/memberships/checkout-sessions-test.ts`, `tests/https/tma-memberships/*-test.ts`.
- Helpers: `tests/utils/stripe-*-test.ts`, `tests/utils/tma-*-test.ts`, `tests/utils/membership-test.ts`.
- Stub the SDK at the method with `stub()` from `tests/utils/stub.ts`. It returns a restore function, which you call in `afterEach`:

```ts
import stripe from '../../../utils/stripe.js';
import { stub } from '../../utils/stub.js';

// tests/https/memberships/checkout-sessions-test.ts
restore = [
  stub(stripe.checkout.sessions, 'create', ((params: Created) => {
    created = params;
    return Promise.resolve({ url: 'https://checkout.stripe.test/c/pay/1' });
  }) as unknown as typeof stripe.checkout.sessions.create),
];
// afterEach: restore.forEach((undo) => { undo(); });
```

- REST apps are exercised through `serve(fn)` / `call(url, …)` from `tests/utils/http-app.ts` (see `balances-test.ts`, `payouts-test.ts`). Callables are exercised by calling their exported `run(...)` (e.g. `checkout-sessions-test.ts`) or by `wrap(fn)` from `firebase-functions-test`.
- Register every new test file in `functions/src/tests/index.ts`. CI runs `pnpm test:functions`; don't run it locally.
