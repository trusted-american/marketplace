# Checkout, memberships and frontend payment UI

A3 does not use `stripe.redirectToCheckout`; `@stripe/stripe-js` 8.x no longer has it. Every Checkout flow gets `session.url` from the backend and navigates to it.

## 1. Agent service orders (REST `stripeCheckoutSessions`)

These are the business cards, logo designs, mailers, Medicare kits, seminar kits and postcards flows under `app/routes/authenticated/services/*` and `app/controllers/authenticated/services/*`.

Route (`app/routes/authenticated/services/business-cards.ts`, trimmed):

```ts
const [{ content: price }, { content: customer }] = await Promise.all([
  this.store.request(findRecord<StripePriceModel>('stripe/price', config.stripe.prices.businessCard)),
  this.store.request(findRecord<StripeCustomerModel>('stripe/customer', user.stripeCustomer!)),
]);

const checkoutSession = this.store.createRecord<StripeCheckoutSessionModel>(
  'stripe/checkout/session',
  {
    customer,
    lineItems: [{ price: price.id!, quantity: 1 } as StripeCheckoutLineItemModel],
    mode: 'payment',
    successURL: `${location.origin}${url}`,
    cancelURL: `${location.origin}${url}`,
  },
);
```

Template (`app/templates/authenticated/services/business-cards.gts`):

```ts
await checkoutSession.save();          // POST stripeCheckoutSessions
order.checkoutSession = checkoutSession.id;
await order.save();
open(checkoutSession.url, '_self');
```

Backend (`https/stripe/checkout/sessions.ts`):

- Requires `authUser`, even though the app is created with `disableAuthentication: true`.
- Checks `mayActAsCustomer(authUser, customer)`.
- Rejects any `success_url`/`cancel_url` that fails `isOwnURL`.
- Forwards only `customer`, `line_items`, `mode`, `success_url`, `cancel_url`, `payment_method_types` and `currency`.

Fulfilment is done by the webhook (`checkout.session.completed` → `handleCompletedCheckoutSession`):

- It maps line 0's product id to an order collection: `STRIPE_BUSINESS_CARD_PRODUCT_ID` → `businessCardOrders`, `STRIPE_LOGO_DESIGN_PRODUCT_ID` → `logoDesignOrders`, `STRIPE_MAILER_PRODUCT_ID` → `mailerOrders`, `STRIPE_MEDICARE_KIT_PRODUCT_ID` → `medicareKitOrders`.
- It finds the order by `checkoutSession == session.id` and sets `status: 'paid'` unless the order is already paid. It throws if the order is missing, so Stripe retries.
- It then notifies admins and the agent. The agent also gets an email for postcard, seminar-kit and journey purchases (`STRIPE_POSTCARD_PRODUCT_ID`, `STRIPE_SEMINAR_KIT_PRODUCT_ID`, `STRIPE_JOURNEY_{SELF,AUTO}_PRICE_ID`).

Some services (`blogs`, `nextdoor-ads`, `retention-campaigns`) embed a hosted `<stripe-pricing-table pricing-table-id={{config.stripe.pricingTables.…}}>` instead.

## 2. TMA memberships (callables)

All of these are `onCall` with `{ cors: true }`. Each one exports a testable `run(...)` next to the `export default onCall(...)`. They take a caller-generated `attempt` for the idempotency key, and they build return URLs from `CLIENT_ORIGIN` plus an enum. They never accept a URL from the caller.

| Export | File | What it does |
|---|---|---|
| `https_memberships_checkout_sessions` | `https/memberships/checkout-sessions.ts` | Unauthenticated, for the contact-form / pURL path. Checks the contact, the optional recipient token, that the form offers the plan (`offersMembershipType`), and that no current/spouse membership exists. Then `checkout.sessions.create({ customer: client.stripeCustomer, client_reference_id: clientId, line_items: [{ price, quantity: 1 }], mode: 'subscription', success_url, cancel_url }, { idempotencyKey: \`ms-${clientId}-${type}-${attempt}\` })` and returns `{ url }` |
| `https_tma_memberships_agent_checkout` | `https/tma-memberships/agent-checkout.ts` → `_shared.ts` `mintAgentCheckoutSession(loaded, 'agent')` | Agent-side Checkout. Creates the contact's customer if missing (`ensureStripeCustomer`, key `cust-${clientId}`). Reuses an open Session from the last 30 minutes for the same plan and audience, and expires the other audience's open Session. Metadata is `{ membershipTypeIntent, source: 'agent', audience }` |
| `https_tma_memberships_agent_send` | `agent-send.ts` | Same mint with `audience: 'recipient'`, but **emails** the URL and returns `sent: true/false`, never the URL |
| `https_tma_memberships_group_checkout` | `group-checkout.ts` → `purchaseAgentGroupMembership` | Group plan bought by the agent on the employer's saved card. No Checkout: returns `{ subscriptionId }` |
| `https_memberships_group_subscriptions` | `https/memberships/group-subscriptions.ts` | The member's side of a group plan. Requires the contact's link token, then `loadGroupPurchase` and `purchaseGroupMembership` |
| `https_groups_customer` | `https/groups/customer.ts` | Setup-mode Checkout (`mode: 'setup'`, `currency: 'usd'`) to save a card on the employer's customer (`ensureGroupCustomer`). `area` enum, metadata `{ source, group, area }` on both the Session and `setup_intent_data` |
| `https_tma_memberships_payment_update` | `payment-update.ts` | Setup-mode Session to replace a failing card. Metadata from `paymentUpdateMetadata(subscriptionId, clientId)`. The webhook applies it (see `04-webhook-events.md`) |
| `https_tma_memberships_cancel_immediately` | `cancel-immediately.ts` | `subscriptions.cancel(id, { prorate: false, invoice_now: false, cancellation_details })`, then voids open invoices and closes the enrollment |

Group plans create the subscription directly (`utils/tma-group-membership.ts`):

```ts
const params: Stripe.SubscriptionCreateParams = {
  customer: purchase.customerId,               // the employer's groups.stripeCustomer
  items: [{ price, quantity: 1 }],
  default_payment_method: purchase.paymentMethodId,
  payment_behavior: 'error_if_incomplete',
  ...(endsWithTerm ? { cancel_at_period_end: true } : {}),
  metadata: {
    client_id: purchase.clientId,
    group_id: purchase.groupId,
    group: purchase.group.companyName ?? '',
    method: GROUP_PURCHASE_METHOD,
  },
};
const subscription = await stripe.subscriptions.create(params, {
  idempotencyKey: `grp-ms-${purchase.clientId}-${membershipType}-${attempt}`,
});
```

`metadata.client_id` is what tells the webhook which contact to enroll when several contacts share one employer customer.

Frontend callers: `app/services/tma-purl-recipients.ts` and `app/services/tma-groups.ts`. Both wrap `httpsCallable<Req, Res>(getFunctions(), name)`.

## 3. pURL payment page (PaymentIntent + Payment Element)

- `https_purls_create` (owner or admin) mints a random token into the server-only `purls` collection: `{ client, subscription, title, expiresAt }`.
- `https_purls_get` (public) checks the token, expiry and that the subscription bills `client.stripeCustomer`. It returns `{ title, amount, currency, clientSecret }` from the subscription's `latest_invoice.payment_intent`.
- `app/routes/client.ts` calls `https_purls_get`. `app/templates/client.gts` renders `StripePayment` with `@clientSecret` and confirms with:

```ts
const { error } = await this.stripe!.confirmPayment({
  elements: this.elements!,
  confirmParams: { return_url: location.origin },
  redirect: 'if_required',
});
```

## 4. Frontend Stripe.js components

Both components load Stripe.js inside an `ember-modifier` `modifier`, using `loadStripe(config.stripe.publishableKey)`.

| Component | Element | Output |
|---|---|---|
| `app/components/stripe-payment.gts` | `stripe.elements({ clientSecret })` → `elements.create('payment')` | Calls `@onSetup(stripe, elements)` and `@onChange(isComplete)`. Takes `@paymentIntent` (model) or a raw `@clientSecret` |
| `app/components/editors/stripe/payment-method.gts` | `stripe.elements()` → `elements.create('card', { hidePostalCode: true, style })` | On complete, `createPaymentMethod({ type: 'card', card, billing_details })` sets `model.token`. Saving the `stripe/payment-method` record POSTs `{ customer, token }` to `stripePaymentMethods`, which runs `paymentMethods.attach` |

Saved cards, promotion codes and billing history (`app/controllers/authenticated/services/websites.ts`, `app/templates/authenticated/settings/billing/index.gts`) go through the `stripe/payment-method`, `stripe/customer`, `stripe/promotion-code`, `stripe/invoice` and `stripe/subscription` models and their REST endpoints. Presentational pieces live under `app/components/{editors,lists,panes,viewers,badges}/stripe/`.
