## HTTPS function inventory

Generated from `functions/src/https/**` and `functions/src/index.ts` at A3 `ed51c4f2dd`. If this
disagrees with the repo, the repo wins.

### Callables (`onCall`) — called with `httpsCallable(getFunctions(), '<name>')`

| Name | File | Purpose |
|------|------|---------|
| `https_agencies_export_book_of_business` | `agencies/export-book-of-business.ts` | Users with current contracts for a carrier (called from `app/models/agency.ts`) |
| `https_carriers_export_users` | `carriers/export-users.ts` | Contracts for users whose upline is this agency (`app/models/carrier.ts`) |
| `https_client_form_recipients_export` / `_get` / `_list` / `_mint` / `_send` / `_submit` | `client-form-recipients/*.ts` | Personalized membership-form links: export, read by token (unauthenticated), list, mint without mailing, send, submit (unauthenticated) |
| `https_clients_merge` / `https_clients_unmerge` | `clients/{merge,unmerge}.ts` | Merge duplicate contacts in one transaction (with `dryRun`) and undo it (`app/services/client-merges.ts`) |
| `https_clients_send_email` | `clients/send-email.ts` | Agent emails a contact a pinned link |
| `https_groups_contact_employer` / `_customer` / `_form_employer` | `groups/*.ts` | Employer-billed (group) memberships: which employer card applies, card-setup session, employer behind a link (`app/services/tma-groups.ts`) |
| `https_memberships_checkout_sessions` | `memberships/checkout-sessions.ts` | Stripe Checkout Session for a membership (unauthenticated, link-token based) |
| `https_memberships_group_subscriptions` | `memberships/group-subscriptions.ts` | Member puts the membership on the employer's card |
| `https_purls_create` / `https_purls_get` | `purls/{create,get}.ts` | Expiring payment-link tokens in server-only `purls`; `get` returns the PaymentIntent client secret (`app/routes/client.ts`) |
| `https_stripe_login_links` | `stripe/login-links.ts` | Stripe Express dashboard login link for the agent (`app/components/tma/stripe-link.gts`) |
| `https_tma_memberships_agent_checkout` / `_agent_send` / `_group_checkout` / `_payment_update` / `_cancel_immediately` | `tma-memberships/*.ts` | Agent-driven TMA membership checkout, send link, group purchase, payment-method update session, immediate cancel |
| `https_users_check_email` | `users/check-email.ts` | Email uniqueness (own id unless admin) |
| `https_users_generate_password` | `users/generate-password.ts` | Admin-only random password |
| `https_users_impersonate` | `users/impersonate.ts` | Admin with `canImpersonateUser` gets a custom token for another user |
| `https_users_register` | `users/register.ts` | Admin creates/reconciles the Auth account for a user doc |
| `openaiResponses` | `openai/responses.ts` | OpenAI Responses API with a fixed prompt allowlist (camelCase name; no frontend caller) |

Many callables split the logic into an exported `run(uid, data)` and keep the default export
thin — `export default onCall<Body, Promise<Result>>({ cors: true }, (request) => run(request.auth?.uid, request.data));`
— so tests can call `run` directly (e.g. `tests/https/clients/merge-test.ts`). Only the default
export is registered.

### REST apps (`createHttpApp` + `onRequest`) — loaded by Ember Data adapters

| Export | File | Routes |
|--------|------|--------|
| `algoliaApiKeys` | `algolia/api-keys.ts` | `GET /:id` — per-user secured search key |
| `firebaseUsers` | `firebase/users.ts` | `GET /:id` — Auth user record (admin) |
| `mailgunDomains` | `mailgun/domains.ts` | `GET /:id` — domain stats (admin) |
| `mailgunMessages` | `mailgun/messages.ts` | `GET /:id` — stored message by base64 URL id (admin) |
| `pandadocDocuments` | `pandadoc/documents.ts` | `POST /`, `GET /`, `GET /:id`, `GET /:id/download` |
| `pandadocForms` | `pandadoc/forms.ts` | `GET /` (admin) |
| `pandadocTemplates` | `pandadoc/templates.ts` | `GET /`, `GET /:id` (admin) |
| `stripeAccountLinks` | `stripe/account-links.ts` | `POST` — Connect onboarding link |
| `stripeAccounts` | `stripe/accounts.ts` | `GET`, `POST` — Connect accounts |
| `stripeBalances`, `stripeBalanceTransactions`, `stripeCharges`, `stripeCoupons`, `stripePrices`, `stripeProducts`, `stripePromotionCodes`, `stripeTransfers` | `stripe/*.ts` | `GET` |
| `stripeCheckoutSessions` | `stripe/checkout/sessions.ts` | `POST` |
| `stripeCommissions` | `stripe/commissions.ts` | `GET`, `POST` — commission report/export (`timeoutSeconds: 300`) |
| `stripeCustomers`, `stripePaymentIntents`, `stripeSubscriptions` | `stripe/*.ts` | `GET`, `POST`, `PUT` |
| `stripeInvoices`, `stripePayouts` | `stripe/*.ts` | `GET`, `POST` |
| `stripePaymentMethods` | `stripe/payment-methods.ts` | `GET`, `POST`, `DELETE` |

Mailgun/PandaDoc/Algolia/Firebase apps answer JSON:API documents (`{ data: { type, id,
attributes } }`, typed with `jsonapi-typescript`); Stripe apps return raw Stripe objects that
`app/serializers/stripe.ts` normalizes. Some Stripe apps use
`createHttpApp({ disableAuthentication: true })` for anonymous checkout flows. Details: the
`express-http` and `stripe` skills.

### Raw webhooks (`onRequest`, no `createHttpApp`)

| Export | File | Sender | Verification |
|--------|------|--------|--------------|
| `stripeEvents` | `stripe/events.ts` | Stripe | `stripe.webhooks.constructEvent(req.rawBody, sig, STRIPE_WEBHOOK_SECRET)` |
| `mailgunEvents` | `mailgun/events.ts` | Mailgun | maintainer decision (#2325); don't change as a side fix |
| `https_pandadoc_notify` | `pandadoc/notify.ts` | PandaDoc | maintainer decision (#2325); don't change as a side fix |
