## Configuration and environment

### Runtime options A3 actually sets

Most functions take the defaults. Set an option only when the function needs it, and keep it
next to the function (`const RUNTIME_OPTS: HttpsOptions = { … }` or inline).

| Option | Where A3 uses it |
|--------|------------------|
| `minInstances: 1` | Latency-sensitive REST apps: `https/algolia/api-keys.ts`, `https/stripe/{accounts,account-links,customers,payment-intents,prices,subscriptions}.ts` |
| `cors: true` | Most recent `onCall` callables (`clients/merge.ts`, `groups/*`, `memberships/*`, `tma-memberships/*`, `openai/responses.ts`) |
| `memory` / `timeoutSeconds` | Heavy work: `firestore/exports/write.ts` (`8GiB`, `540`), `firestore/carriers/write.ts` (`2GiB`), `firestore/products/write.ts` (`1GiB`), `https/client-form-recipients/export.ts` (`1GiB`, `300`), `https/stripe/commissions.ts` (`300`), four of the `pubsub/*` jobs (`240`–`1200`) |
| `retry: true` | Four Firestore triggers — see `04-retries-and-idempotency.md` |
| `maxInstances: 1` | `pubsub/send-client-form-recipients.ts` (prevents overlapping runs) |
| `retryCount` | `pubsub/backup-firestore.ts` (`2`) |
| `BlockingOptions` `timeoutSeconds: 30` | `auth/*` blocking functions |

Typed option objects come from the same module as the trigger: `HttpsOptions`
(`firebase-functions/v2/https`), `BlockingOptions` (`firebase-functions/v2/identity`); Firestore
and scheduler options are passed inline. Region is the default `us-central1` everywhere — the
frontend adapter hard-codes it.

### Environment variables — `functions/.env*`

A3 does **not** use `defineSecret`, `defineString` or Secret Manager. Every value is read with
`process.env.NAME` (usually with `!`). The Firebase CLI loads, per its `.env` rules:

| File | Loaded for | Holds (names only) |
|------|-----------|--------------------|
| `functions/.env` | every environment | `SENTRY_DSN`, `ALGOLIA_APPID`, `ALGOLIA_APIKEY`, `ALGOLIA_SEARCHKEY`, `MAILGUN_API_KEY`, `OPEN_AI_KEY`, `INFO_NAME`, `INFO_PHONE`, `INFO_MARKETINGTELEXTENSION` |
| `functions/.env.default` | the `default` alias in `.firebaserc` = production (`taia-brokers-prod`) | `ALGOLIA_PREFIX`, `CLIENT_ORIGIN`, `EMAIL_NOREPLY`, `EMAIL_STATEMENTS`, `EMAIL_SUPPORT`, `MAILGUN_DOMAIN`, `MEDIZUES_API_KEY`, `MEDIZUES_URL`, `PANDADOC_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, the `STRIPE_*_PRODUCT_ID` / `STRIPE_*_PRICE_ID` ids, `TAIA_CARRIER_ID`, `TMA_PRODUCT_ID`, `USER_ID`, `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET`, `ZOHO_REFRESH_TOKEN`, `ZOHO_TMA`, `ZOHO_TMA_LIST` |
| `functions/.env.local` | the emulator only | same keys as `.env.default`, with test/dev values |

Rules:
- **Never copy, quote or log values** —
  refer to variables by name only. `utils/zoho.ts` shows the house style for diagnosing config
  safely: it logs a masked shape (`<unset>`, `<empty>`, length) instead of the value.
- A new variable must be added to `.env.default` **and** `.env.local` (or to `.env` if it's the
  same everywhere). Say so in the PR description — a maintainer supplies the production value.
- Guard a missing value instead of sending the string `"undefined"` to a third party (see the
  `ZOHO_TMA_LIST / ZOHO_TMA missing` check in `utils/zoho.ts`).
- Platform-provided: `FUNCTIONS_EMULATOR === 'true'` in the emulator (used by `index.ts` to
  disable Sentry), `GCLOUD_PROJECT`.
- Tests load `functions/.env` through `dotenv/config` in `src/tests/index.ts` and override
  `ALGOLIA_PREFIX` to `dev_`.

### Cold starts

`index.ts` imports every function module, so module top-level code runs on every cold start of
every function. Keep top-level work cheap: construct clients lazily inside handlers or as a
small shared module (`utils/stripe.ts` exports a single `new Stripe(process.env.STRIPE_SECRET_KEY!)`).
Use `minInstances` only on user-facing endpoints where latency matters — it bills while idle.
