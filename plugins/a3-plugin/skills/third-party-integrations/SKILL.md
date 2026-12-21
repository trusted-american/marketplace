---
name: third-party-integrations
description: Map of every third-party service A3 talks to and where — Stripe, Mailgun, PandaDoc, Algolia, Zoho Campaigns, MediZues, OpenAI (one Responses API callable), Firebase Cloud Messaging, Ritter quote engine, Contact Center Compliance DNC scrub, Intercom, Sentry, Google Maps Places, Vimeo, ECharts, plus the Teams/Netlify deploy hooks — with the integration shapes, env/config names, and which skill to read next
version: 0.2.0
---

# Third-party integrations in A3

Three shapes cover every integration:

1. **Ember Data → Cloud Function proxy** — a model under `app/models/<service>/`, an adapter
   extending `app/adapters/firebase.ts`, and a `createHttpApp` function whose camelCase export
   matches `pathForType` (`stripeCustomers`, `pandadocDocuments`). Keys stay server-side.
2. **Server-only** — Firestore triggers / callables / webhooks call the service from
   `functions/src` with keys from `functions/.env*` (names below; never copy values).
3. **Browser-direct** — an SDK or `RESTAdapter` with a host on the third party, using a
   publishable/public key from `config/environment.js`.

| Service | Shape | Where | Config / env names | Read next |
|---------|-------|-------|--------------------|-----------|
| Stripe | 1 + 2 + 3 | `functions/src/https/stripe/**`, `utils/stripe*.ts`, `utils/tma-*.ts`; `app/adapters/stripe*`, `app/serializers/stripe*`; `@stripe/stripe-js` in `app/components/stripe-payment.gts`, `editors/stripe/payment-method.gts` | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_*_PRODUCT_ID`/`_PRICE_ID`, `TMA_PRODUCT_ID`; frontend `config.stripe.publishableKey` | `stripe` |
| Mailgun | 2 (+1 admin stats) | `utils/send-email.ts`, `firestore/{messages,statements}/write.ts`, `https/mailgun/*` | `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `EMAIL_*`, `INFO_NAME` | `mailgun` |
| PandaDoc | 1 + 2 + embedded iframe | `utils/pandadoc.ts`, `https/pandadoc/*`; `app/components/editors/pandadoc/form.gts` | `PANDADOC_API_KEY`; frontend `config.pandaDoc.forms` | `pandadoc` |
| Algolia | 2 (sync) + 3 (search) | `utils/search.ts`, `https/algolia/api-keys.ts`; `app/services/search.ts` (`@algolia/client-search`) | `ALGOLIA_APPID`, `ALGOLIA_APIKEY`, `ALGOLIA_SEARCHKEY`, `ALGOLIA_PREFIX`; frontend `config.algolia` | `algolia` |
| Zoho Campaigns | 2 | `utils/zoho.ts` `updateZohoClient()`, called by `firestore/enrollments/write.ts` `syncZohoMembership` | `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET`, `ZOHO_REFRESH_TOKEN`, `ZOHO_TMA`, `ZOHO_TMA_LIST` | below |
| MediZues | 2 | `firestore/clients/write.ts` `updateMediZues` | `MEDIZUES_URL`, `MEDIZUES_API_KEY` | below |
| OpenAI | 2 | `https/openai/responses.ts` (`openaiResponses` callable) | `OPEN_AI_KEY` | below |
| Firebase Cloud Messaging | 2 | `firestore/notifications/create.ts` (`getMessaging().send`) | — | `firebase-gcp` |
| Ritter quote engine | 3 | `app/adapters/ritter.ts` (+ `ritter/*`), `app/serializers/ritter*`, `app/models/ritter/*`; routes under `app/routes/authenticated/tools/quotes/` | none (public host) | below |
| Contact Center Compliance (DNC) | 3 | `app/adapters/contact-center-compliance/scrub.ts`, model + serializer; used in `app/components/viewers/client.gts` | frontend `config.contactCenterCompliance.apiKey` | below |
| Intercom | 3 | `app/app.ts` | frontend `config.intercom` | `intercom` |
| Sentry | 2 + 3 | `functions/src/index.ts`, `app/app.ts` | `SENTRY_DSN`; frontend Sentry config | `sentry` |
| Google Maps (Places) | 3 | `app/modifiers/place-autocomplete.ts` (`setOptions` + `importLibrary('places')`) | reuses `config['ember-cloud-firestore-adapter'].firebaseConfig.apiKey` | `google-maps` |
| Vimeo | 3 | `app/components/vimeo-player.gts` (`@vimeo/player`) | — | `vimeo-player` |
| ECharts | 3 (library) | chart components (Highcharts was replaced in #2424) | — | `echarts-charts` |
| Microsoft Teams, Netlify | CI only | `.github/workflows/deploy.yml` (release notes card; frontend deploy) | GitHub secrets | `cloud-functions` (deploy section) |

Removed — don't reintroduce or document as present: HubSpot, Salesforce, TrustedLeads and the
CRM/`activities` code (#2324), Neon Postgres (#2311), OpenAI embeddings / `client-embedding.ts`
(#2010), Highcharts (#2424), Shepherd tours (#2423).

## Webhook signatures

Stripe verifies with `stripe.webhooks.constructEvent(req.rawBody, …)` in
`https/stripe/events.ts`. Verification for Mailgun (`mailgunEvents`) and PandaDoc
(`https_pandadoc_notify`) is a maintainer decision (#2325). Don't change it as a side fix.

## Zoho Campaigns (live; re-added in #2236, logging in #2240)

Syncs TMA membership state to a Zoho Campaigns list. `syncZohoMembership` runs on every
`enrollments` write, skips deletes and non-TMA products (`TMA_PRODUCT_ID`), picks the newest
enrollment on the same subscription, and calls `updateZohoClient(fields, logContext)`:

- OAuth via refresh token (`https://accounts.zoho.com/oauth/v2/token`), access token cached in
  module scope for under an hour.
- `POST https://campaigns.zoho.com/api/v1.1/json/listsubscribe` with `listkey`
  (`ZOHO_TMA_LIST`), JSON `contactinfo`, `resfmt: 'JSON'`. Zoho returns HTTP 200 on errors;
  success is `status === 'success' && code === '0'`.
- Refuses to call if `ZOHO_TMA_LIST`/`ZOHO_TMA` are unset; logs every step with
  `firebase-functions/logger`, masking secrets (`mask()`) and truncating bodies.

## MediZues

`updateMediZues` (`firestore/clients/write.ts`) POSTs `{ DOB, MBI }` to `MEDIZUES_URL` with a
`medizues-api-key` header whenever a client's `dateOfBirth` or `medicareNumber` changes and
both are present; it throws on a non-OK response (no retry configured).

## OpenAI (one callable)

`functions/src/https/openai/responses.ts`, registered as `openaiResponses`:

```ts
export default onCall<RequestData>({ timeoutSeconds: 300, cors: true }, async (request) => {
  if (!request.auth?.uid) {
    throw new HttpsError('unauthenticated', 'Unauthorized');
  }
  const { prompt } = request.data;
  if (!(prompt in prompts)) {
    throw new HttpsError('invalid-argument', 'Invalid prompt');
  }
  const openai = new OpenAI({ apiKey: process.env.OPEN_AI_KEY });
  const response = await openai.responses.create({ model: 'gpt-4.1', input: prompts[prompt] });
  return response.output_text;
});
```

The prompt is chosen from a server-side allowlist (`prompts`, currently only a `test` entry) —
never pass user text through as the prompt. Nothing in `app/` calls it yet. There are no chat
completions, embeddings or vector stores in A3. openai ^5 is installed in `functions/`.

## Ritter quote engine

Browser-direct `RESTAdapter` (`app/adapters/ritter.ts`, host `https://quoteengineapi.ritterim.com`,
`pathForType` strips the `ritter/` prefix). Models `ritter/area`, `ritter/medicare-supplement`,
`ritter/medicare-advantage` (+ `medicare-advantage/benefit`, `/county`); `RitterSerializer`
turns the response `links` array into a map. Queried with
`this.store.request(query<RitterAreaModel>('ritter/area', { … }))` in
`app/routes/authenticated/tools/quotes/{medicare-supplement,medicare-advantage}/**`.

## Contact Center Compliance (DNC scrub)

`app/adapters/contact-center-compliance/scrub.ts` is a `RESTAdapter` on
`https://www.dncscrub.com/app/main/rpc`, sends the `loginId` header from
`config.contactCenterCompliance.apiKey`, always hits `scrub?version=5&output=json`.
`app/components/viewers/client.gts` queries
`query('contact-center-compliance/scrub', { phoneList })` and treats `ResultCode === 'D'` as
do-not-call. The key ships to the browser, so treat that endpoint as low-trust.

## Adding an integration

1. Pick the shape: keys that must stay secret → server-only or the proxy shape; a public key →
   browser-direct is acceptable.
2. Backend: one file per function, client constructed inside the handler (or a tiny
   `utils/<service>.ts`), `captureException` on failure, idempotent if triggered, env name added
   to `functions/.env.default` and `.env.local` (flag it in the PR — a maintainer sets the value).
3. Frontend: model + adapter + serializer under `app/{models,adapters,serializers}/<service>/`.
4. Tests under `functions/src/tests/**` with the third party stubbed (`tests/utils/stub.ts`).

Docs: Stripe https://docs.stripe.com/api · Mailgun https://documentation.mailgun.com/ ·
PandaDoc https://developers.pandadoc.com/ · Algolia https://www.algolia.com/doc/ ·
Zoho Campaigns https://www.zoho.com/campaigns/help/developers/ · OpenAI https://platform.openai.com/docs/api-reference/responses
