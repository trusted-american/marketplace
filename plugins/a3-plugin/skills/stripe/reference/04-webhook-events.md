# Stripe webhook: `functions/src/https/stripe/events.ts`

The webhook is exported as `stripeEvents`. It is a **raw** `onRequest`, not `createHttpApp`, because signature verification needs the unparsed body, which Cloud Functions exposes as `req.rawBody`. The file is large (~2.6k lines). Read the handler you are touching, not the whole file.

## Entry point

```ts
// 400 on missing/invalid signature so a misconfigured secret is not retried
// forever; 500 on handler failure — the write paths are idempotent under
// Stripe redelivery.
export default onRequest(async (req, res) => {
  const signature = req.headers['stripe-signature'];
  const secret = process.env.STRIPE_WEBHOOK_SECRET;

  if (!signature || !secret) {
    captureException(new Error('Stripe webhook invoked without signature/secret'));
    res.sendStatus(HttpStatus.BAD_REQUEST);
    return;
  }

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(req.rawBody, signature, secret);
  } catch (error) {
    captureException(error);
    res.sendStatus(HttpStatus.BAD_REQUEST);
    return;
  }

  try {
    await dispatch(event);
    res.sendStatus(HttpStatus.OK);
  } catch (error) {
    captureException(error);
    res.sendStatus(HttpStatus.INTERNAL_SERVER_ERROR);
  }
});
```

The Stripe webhook verifies its signature with `constructEvent` (above). Leave the Mailgun (`mailgunEvents`) and PandaDoc (`https_pandadoc_notify`) handlers' verification as it is during Stripe work; it is a maintainer decision (#2325).

## `dispatch(event)`: events handled

| Event | Handler | Effect |
|---|---|---|
| `checkout.session.completed` | `handleCompletedSetupSession` when `mode === 'setup'`; otherwise retrieves the session with `expand: ['line_items']` → `handleCompletedCheckoutSession` | Setup mode applies a payment update. Payment mode marks the order `paid` and notifies admins and the agent (see `03-checkout-and-memberships.md`) |
| `setup_intent.succeeded` | `handleSucceededSetupIntent` | `applySetupIntentToSubscription` (`utils/tma-payment-update.ts`) swaps the subscription's payment method, then adds an enrollment note with id `payment-update-${setupIntent.id}` (`create()`, so a duplicate fails) |
| `customer.subscription.created` / `.updated` | `handleActiveSubscription`, for `status === 'active'` only | `classifyChange` returns `'provision'`, `'cancel-auto-renew'` or `'reenable-auto-renew'`. Membership products go to `handleCreatedSubscriptionMembership`, which creates or supersedes the term's enrollment under `TAIA_CARRIER_ID` / `TMA_PRODUCT_ID` with `stripeSubscription` and a derived policy number, or records the auto-renew change |
| `customer.subscription.deleted` | `handleDeletedSubscription` | Membership: records a Sentry audit event (`error` when Stripe ended it for non-payment), closes the latest enrollment (`endedSubscriptionUpdate` / `endedSubscriptionNote` from `utils/tma-subscription-ended.ts`), and on non-payment notifies the agent. Other products: an admin notification |
| `invoice.paid` | `handlePaidInvoice` | Agent and referral transfers (see `02-connect-and-payouts.md`) |
| `invoice.payment_failed` | `handlePaymentFailedInvoice` | Agent's own invoice: admin notification. Member's invoice: resolves the contact, moves an open enrollment to `contact-carrier` with a note, and notifies the agent. An unknown customer is logged, not thrown, to avoid a retry storm |
| `charge.dispute.created` | `flagEnrollmentFromCharge(charge, STATUS_REASON.dispute)` | Moves an open (`pending`/`approved`) enrollment to `contact-carrier` with a status reason, and notifies the agent |
| `charge.refunded` | `flagEnrollmentFromCharge(charge, STATUS_REASON.refund)` | Same as dispute |
| `account.updated` | `handleUpdatedAccount` | First time `payouts_enabled`: sets the `tmaStripeSetupNotifiedAt` marker and records a Sentry audit event |
| anything else | `default: return` | Returns 200, so Stripe stops retrying |

`resolveClientDoc` decides which contact a subscription belongs to. It uses `subscription.metadata.client_id` (group plans) and otherwise the contact whose `stripeCustomer` matches. If neither fits, it **throws**, so Stripe redelivers once someone fixes the data.

**Local forwarding gap.** The root `package.json` script `start:stripe` forwards only `checkout.session.completed`, `customer.subscription.{created,updated,deleted}`, `invoice.paid`, `invoice.payment_failed`, `setup_intent.succeeded` and `account.updated` to the emulator. It does **not** forward `charge.dispute.created` or `charge.refunded`. If you add a new event type, add it to that list too, and to the webhook endpoint's enabled events in the Stripe Dashboard. The Dashboard change is a human step.

## Writing handlers that survive redelivery

Stripe retries failed deliveries for days and may deliver concurrently. The existing patterns:

- **Idempotency keys** on every money-moving call, e.g. `transfer_${invoice.id}`.
- **Marker documents** created with `ref.create(...)`, which fails if the doc exists: `stripePayoutAlerts/{invoiceId}` and `{invoiceId}_referrer`, and enrollment notes keyed by SetupIntent id.
- **Transactions** for one-time flags (`tmaStripeSetupNotifiedAt`).
- **Status checks** before writes (an order already `paid` returns early).
- **Throw to retry, return to drop.** Throw when the data is missing but may be fixed later (unknown order, unknown contact). Return when there is nothing to do (non-membership product, `$0` invoice, inactive subscription).
- **Audit trail.** `tmaAudit.record(level, title, message, context)` wraps `recordTmaEvent` (`utils/tma-audit.ts`), which writes a Sentry event fingerprinted by title. It is **not** a Firestore write. Use `'error'` for anything a person must follow up on.

## Test seams

The file exports its handlers (`dispatch`, `handlePaidInvoice`, `handleCompletedCheckoutSession`, `classifyChange`, `isWindingDown`, …). It also exports two mutable objects that tests swap out:

```ts
export const tmaAudit = { record: recordTmaEvent };
export const stripeEventsMailer = { send: sendEmail };
```

`functions/src/tests/https/stripe/events-test.ts` builds `Stripe.Event`-shaped objects and calls `dispatch(event)` or the handlers directly. It stubs Stripe SDK methods with `stub(stripe.transfers, 'list', …)` from `tests/utils/stub.ts`, and checks the Firestore emulator for results. `renewal-chaos-test.ts` and `transfer-chaos-test.ts` replay randomized redelivery sequences. Add new cases to these files rather than starting a parallel harness.
