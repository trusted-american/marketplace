# Connect accounts and agent payouts

Agents are paid through Stripe Connect accounts that use the **Express dashboard**. The id lives on `users.stripeAccount`. Membership revenue lands on the platform account, and the webhook moves each agent's share with a separate **transfer**. A3 uses no destination charges, application fees or `on_behalf_of`.

## Account creation: `POST stripeAccounts` (`https/stripe/accounts.ts`)

```ts
// Never create a second account: a double click or a retry returns the
// one this user already has.
if (authUser.stripeAccount) {
  const existing = await stripe.accounts.retrieve(authUser.stripeAccount);
  res.send(existing);
  return;
}

const account = await stripe.accounts.create({
  controller: {
    stripe_dashboard: { type: 'express' },
    fees: { payer: 'application' },
    losses: { payments: 'application' },
  },
  business_type: 'individual',
  individual: {
    first_name: authUser.firstName ?? undefined,
    last_name: authUser.lastName ?? undefined,
    email: authUser.email,
  },
  metadata: { user: authUser.id! },
});

// Persist here, not in the browser: a client that fails between the two
// would strand a live account.
await getFirestore().collection('users').doc(authUser.id!).update({
  stripeAccount: account.id,
  modifiedAt: FieldValue.serverTimestamp(),
});
```

The account is configured with `controller` properties. There is no `type: 'express'` or `capabilities` block.

## Onboarding link: `POST stripeAccountLinks` (`account-links.ts`)

The caller may only link their own account (`authUser.stripeAccount === account`). The route uses `type: 'account_onboarding'`. When the body has `collect === 'eventually_due'`, it adds `collection_options: { fields: 'eventually_due', future_requirements: 'include' }`, which the `/tma/stripe` requirements heads-up uses. The response is `{ ...accountLink, id: 0 }`, because Ember Data needs an id.

Frontend (`app/components/tma/onboarding.gts`):

```ts
this.newAccount = this.store.createRecord<StripeAccountModel>('stripe/account', {});
await this.newAccount.save(); // the endpoint writes users.stripeAccount itself
// … reload the user, then:
this.accountLink = this.store.createRecord<StripeAccountLinkModel>('stripe/account-link', {
  account: this.args.user.stripeAccount!,
  returnURL,
  refreshURL: returnURL,
});
await this.accountLink.save();
location.href = this.accountLink.url;
```

`app/components/tma/stripe-requirements.gts` creates account links the same way.

## Express dashboard: `https_stripe_login_links` (`login-links.ts`)

This is an `onCall`. It loads `users/{request.auth.uid}`, throws `HttpsError('invalid-argument', …)` when there is no `stripeAccount`, and returns `stripe.accounts.createLoginLink(stripeAccount)`. It is called from `app/components/tma/stripe-link.gts`.

## `account.updated` → `handleUpdatedAccount` (`events.ts`)

- The handler ignores the event unless `account.payouts_enabled`.
- It finds the user by `where('stripeAccount', '==', account.id)`, and throws if there is none, so Stripe retries.
- In a transaction, it sets `users.tmaStripeSetupNotifiedAt` once, then writes a `tmaAudit.record('info', 'Stripe Account Setup', …)` Sentry audit event. No email or in-app notification is sent.

## Payouts: `invoice.paid` → `handlePaidInvoice` (`events.ts`)

Order of operations:

1. Map line 0's product to a membership type with `membershipTypeForProductId`. Return if the product isn't a membership.
2. Skip proration invoices and invoices with `amount_paid <= 0`.
3. Get the payout with `resolvePayoutForInvoice(type, amount_paid)` from `MEMBERSHIP_CATALOG` (`utils/membership.ts`). An unexpected amount is skipped and recorded as an audit error for a person to reconcile.
4. Resolve the contact from `subscription.metadata.client_id`, falling back to the customer. The agent is `client.user`, and the agent must have `stripeAccount`.
5. If `stripePayoutAlerts/{invoice.id}` already records a transfer, the invoice is done.
6. **Referral slice.** If `client.tmaReferredBy` is a different agent with a `stripeAccount`, `splitPayoutForReferral` takes `REFERRAL_PAYOUT_CENTS` off the owning agent's share. That slice is sent first, with key `transfer_${invoice.id}_referrer` and `metadata[PAYOUT_ROLE_KEY] = REFERRER_PAYOUT_ROLE`.
7. **Owning leg**:

```ts
transfer = await stripe.transfers.create(
  {
    amount: agentCents,
    currency: invoice.currency,
    destination: stripeAccount,
    description: `For Client ${clientDoc.id} (${client.lastName!}, ${client.firstName!}.)`,
    metadata: {
      clientId: clientDoc.id,
      invoiceId: invoice.id,
      // Skip the key entirely when absent — Stripe stores empty strings
      // literally, which pollutes future metadata searches.
      ...(subscriptionId ? { subscriptionId } : {}),
    },
    transfer_group: buildClientTransferGroup(clientDoc.id),
  },
  { idempotencyKey: `transfer_${invoice.id}` },
);
```

8. Record `stripePayoutAlerts/{invoice.id}` with `payoutRef.create({ transfer, invoice, createdAt, referrerCents, referrerTransfer, referrer })`. Because `create` fails when the doc already exists, the marker also serializes concurrent deliveries.

How failures are handled:

- **Idempotency race** (`idempotency_key_in_use` or 409): the handler rethrows, so the webhook returns 500 and Stripe redelivers.
- **Key mismatch** (`StripeIdempotencyError`, i.e. the key was reused with different parameters): `findEarlierTransfer` settles the invoice on the transfer that already exists.
- **Lookups that can't be resolved**: these are recorded with `tmaAudit.record('error', …)`, which is a Sentry event fingerprinted by title, so a person can follow up.

Payouts created before August 2026 carry no metadata or `transfer_group`. Anything that maps a transfer back to a contact must use `clientIdForTransfer` (`utils/stripe-transfer-client.ts`), which also parses the description.

## Reading money movement

| Endpoint | Backed by |
|---|---|
| `GET stripeCommissions` | The commission checklist. Memberships lined up against invoices and transfers (`utils/tma-commissions.ts` `reconcileCommissions`); admins may pass `?userId=` |
| `GET stripeCommissions/other-activity` | `filterAccountActivity` (`utils/stripe-account-activity.ts`): adjustments, refunds, disputes and unclaimed transfers |
| `POST stripeCommissions/export` | Line-item export (`utils/stripe-commissions-export.ts`), written through `utils/export.ts` as an Export doc |
| `GET stripePayouts`, `/summaries/:id`, `/deposits/:id` | Bank payouts on the agent's account (`{ stripeAccount }` request option), `summarizeAccountPayouts`, and `findTransferDeposit` |
| `GET stripeTransfers` | Filtered by `destination`, by client (`listTransfersForClient`) or by payout (`listTransfersForPayout`) |
| `GET stripeBalances/:id`, `GET stripeBalanceTransactions` | `balance.retrieve({ stripeAccount })` and `balanceTransactions.list(...)` for the resolved account |

These reads deliberately page through everything with `autoPagingToArray` under explicit caps and low concurrency, to stay inside Stripe's read rate limit. Keep the caps when you extend them.
