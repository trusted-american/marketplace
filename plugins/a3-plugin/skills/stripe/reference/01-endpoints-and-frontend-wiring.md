# Stripe endpoints and frontend wiring

All backend files live in `functions/src/https/stripe/` and are registered in `functions/src/index.ts`.

## Backend exports

REST apps are `createHttpApp()` + `app.<verb><Params, ResBody, ReqBody, Query, Locals>(path, handler)` + `export default onRequest([opts,] app)`. "Optional auth" means `createHttpApp({ disableAuthentication: true })`: a request with no `Authorization` header reaches the handler with `res.locals.authUser` unset. A request that sends a bad token still gets a 401.

| Export (`index.ts`) | File | Kind | Routes | Access checks (read the file before changing) |
|---|---|---|---|---|
| `stripeAccounts` | `accounts.ts` | REST | `POST /`, `GET /:id` | POST creates the caller's Connect account, or returns the existing one. GET: owner, or admin + `isKnownConnectedAccount` |
| `stripeAccountLinks` | `account-links.ts` | REST | `POST /` | `account` must equal `authUser.stripeAccount` |
| `https_stripe_login_links` | `login-links.ts` | `onCall` | n/a | Caller's own `stripeAccount` → `accounts.createLoginLink` |
| `stripeBalances` | `balances.ts` | REST | `GET /:id` | `resolveTargetUser` (admin `?userId=`) → `balance.retrieve({ stripeAccount })` |
| `stripeBalanceTransactions` | `balance-transactions.ts` | REST | `GET /` | Own account, or admin + known account |
| `stripeCharges` | `charges.ts` | REST | `GET /`, `GET /:id` | List is admin-only |
| `stripeCheckoutSessions` | `checkout/sessions.ts` | REST, optional auth | `POST /` | Requires `authUser` anyway, plus `mayActAsCustomer` and `isOwnURL` on both return URLs |
| `stripeCommissions` | `commissions.ts` | REST (`timeoutSeconds: 300`) | `GET /`, `GET /other-activity`, `POST /export` | `resolveTargetUser` |
| `stripeCoupons` | `coupons.ts` | REST | `GET /:id` | Authenticated |
| `stripeCustomers` | `customers.ts` | REST, optional auth | `POST /`, `GET /:id`, `PUT /:id` | Used by the anonymous checkout pages. Follow `invoices.ts` for per-route access checks |
| `stripeEvents` | `events.ts` | raw `onRequest` webhook | n/a | Stripe signature (see `04-webhook-events.md`) |
| `stripeInvoices` | `invoices.ts` | REST, optional auth | `POST /`, `GET /`, `GET /:id` | Create is admin-only. List: admin, own customer, or `ownsSubscriptionContact` |
| `stripePaymentIntents` | `payment-intents.ts` | REST, optional auth | `POST /`, `GET /`, `GET /:id`, `PUT /:id` | Used by the anonymous checkout pages. Follow `invoices.ts` for per-route access checks |
| `stripePaymentMethods` | `payment-methods.ts` | REST | `POST /` (attach), `GET /`, `GET /:id`, `DELETE /:id` (detach) | List: admin or own `stripeCustomer` |
| `stripePayouts` | `payouts.ts` | REST | `POST /`, `GET /`, `GET /summaries/:id`, `GET /deposits/:id` | Admin naming no account sees platform payouts. Others see only their own account |
| `stripePrices` | `prices.ts` | REST, optional auth | `GET /`, `GET /:id` | Public reads |
| `stripeProducts` | `products.ts` | REST | `GET /`, `GET /:id` | Authenticated |
| `stripePromotionCodes` | `promotion-codes.ts` | REST, optional auth | `GET /`, `GET /:id` | Public reads |
| `stripeSubscriptions` | `subscriptions.ts` | REST, optional auth | `POST /`, `GET /`, `GET /:id`, `PUT /:id` | POST: `authUser` + `mayActAsCustomer`, and it rejects `client_id`/`group_id` metadata. Responses go through `subscriptionForWire` |
| `stripeTransfers` | `transfers.ts` | REST | `GET /` | Own `destination`, or admin |

The membership and group callables that also call Stripe are in other directories: `https/memberships/*`, `https/tma-memberships/*`, `https/groups/customer.ts` and `https/purls/*`. See `03-checkout-and-memberships.md`.

### Route shape to copy (`accounts.ts`, trimmed)

```ts
import { captureException } from '@sentry/node';
import { onRequest } from 'firebase-functions/v2/https';
import type Stripe from 'stripe';
import { type Locals, createHttpApp } from '../../utils/create-http-app.js';
import HttpStatus from '../../utils/http-status.js';
import { isKnownConnectedAccount } from '../../utils/stripe-accounts.js';
import stripe from '../../utils/stripe.js';

const app = createHttpApp();

app.get<{ id: string }, Stripe.Account, unknown, unknown, Locals>(
  '/:id',
  async (req, res) => {
    const { authUser } = res.locals;
    const { id } = req.params;

    const isOwner = authUser.stripeAccount === id;
    if (!isOwner) {
      if (!authUser.permission.isAdmin) {
        res.sendStatus(HttpStatus.FORBIDDEN);
        return;
      }
      if (!(await isKnownConnectedAccount(id))) {
        res.sendStatus(HttpStatus.FORBIDDEN);
        return;
      }
    }

    try {
      const account = await stripe.accounts.retrieve(id);
      res.send(account);
    } catch (error) {
      captureException(error);
      res.sendStatus(HttpStatus.NOT_FOUND);
    }
  },
);

export default onRequest({ minInstances: 1 }, app);
```

Stripe REST routes return the **raw Stripe object or list** (`res.send(customer)`, `res.send(response)` for `ApiList`). They do not return JSON:API. That differs from the Mailgun, PandaDoc and Algolia apps, which wrap in `{ data: { type, id, attributes } }`.

Connect-scoped calls pass the account as a request option: `stripe.payouts.create({ amount, currency }, { stripeAccount: authUser.stripeAccount })`.

## Frontend wiring

| Layer | Files | What it does |
|---|---|---|
| Models | `app/models/stripe/*.ts`, `app/models/stripe/checkout/{session,line-item}.ts` | Types like `stripe/customer`, `stripe/checkout/session` |
| Adapters | `app/adapters/stripe.ts` (`StripeAdapter extends FirebaseAdapter`), plus per-model `app/adapters/stripe/*.ts` | `adapterOptions.userId` becomes `?userId=` for admin views |
| Base adapter | `app/adapters/firebase.ts` | Host is the Functions URL in production, or the emulator host/port from config. Adds `Authorization: Bearer <token>` and invalidates the session on 401 |
| Serializer | `app/serializers/stripe.ts` (`JSONSerializer` + `EmbeddedRecordsMixin`) | `keyForAttribute` → `underscore` (camelCase attrs ↔ Stripe snake_case). List payload `data` → records, `has_more` → `meta.hasMore` |

**Export name ↔ model type.** `FirebaseAdapter.pathForType` replaces `/` with `-`, and then `RESTAdapter.pathForType` camelizes and pluralizes:

- `stripe/customer` → `stripeCustomers`
- `stripe/checkout/session` → `stripeCheckoutSessions`

So a new REST app's export name must equal that string, or the model can't reach it. Per-model adapters override the path for sub-routes:

| Model | Path |
|---|---|
| `stripe/account-transaction` | `stripeCommissions/other-activity` |
| `stripe/commission-export` | `stripeCommissions/export` |
| `stripe/commission-deposit` | `stripePayouts/deposits` |
| `stripe/payout-summary` | `stripePayouts/summaries` |

Callables bypass Ember Data:

```ts
// app/components/tma/stripe-link.gts
const { data } = await httpsCallable<unknown, { url: string }>(
  getFunctions(),
  'https_stripe_login_links',
)();
location.href = data.url;
```

Services wrap the membership callables: `app/services/tma-purl-recipients.ts` (checkout, agent send, payment update, cancel immediately) and `app/services/tma-groups.ts` (`https_groups_customer`, `https_tma_memberships_group_checkout`).
