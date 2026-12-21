---
name: cloud-functions
description: A3 Cloud Functions (firebase-functions 6, v2 APIs, Node 22 ESM) — functions/src layout, index.ts registration and the three naming conventions, onCall + HttpsError callables, createHttpApp REST endpoints, raw webhooks, Firestore/RTDB/identity/schedule triggers, .env config, retries and idempotency (claimSend), events audit trail, notifications, mocha + firebase-functions-test, emulator on :5002, release-driven deploy, and inventories of every trigger and HTTPS function
version: 0.3.0
---

# A3 Cloud Functions

A3's backend is one Firebase codebase in `functions/` (firebase-functions 6.x, v2 APIs only;
firebase-admin 13; Node 22; `"type": "module"` with `module: NodeNext`, so every relative
import ends in `.js`). One project: `taia-brokers-prod` (`.firebaserc`), region `us-central1`.

## How to use this skill

This file is an **index**. The detail lives in `reference/`. Find your topic below, read
that one file, and stop. Never read the whole `reference/` directory.

| File | Covers |
|------|--------|
| `reference/01-layout-and-registration.md` | `functions/src` tree, `index.ts` registration, the three naming conventions, backend models + `converter` |
| `reference/02-trigger-types.md` | Real signatures for every trigger kind A3 uses (Firestore, onCall, onRequest, onSchedule, identity blocking, RTDB) |
| `reference/03-configuration-and-env.md` | Per-function options A3 sets, `functions/.env*` files, env var names |
| `reference/04-retries-and-idempotency.md` | `retry: true` triggers, `claimSend`, Stripe idempotency keys, re-entrant triggers |
| `reference/05-testing.md` | mocha + firebase-functions-test, `src/tests/index.ts` registration, rules tests on `demo-rules`, `tests/utils/*` |
| `reference/06-emulator.md` | Emulator ports (functions :5002), `demo-project`, URLs, Stripe CLI forwarding |
| `reference/07-errors-and-logging.md` | `HttpsError`, `HttpStatus`, `captureException`, `firebase-functions/logger` |
| `reference/08-shared-utils-and-integrations.md` | `events` audit trail, notifications/messages, email, search, Zoho, MediZues, TMA/Stripe domain utils |
| `reference/09-firestore-triggers.md` | Every Firestore trigger file by collection with its export names |
| `reference/10-https-functions.md` | Every callable, `createHttpApp` app and webhook, by area |

Related skills: `express-http` (createHttpApp details), `stripe`, `mailgun`, `pandadoc`,
`algolia`, `deep-object-diff`, `firebase-gcp` (Admin SDK), `firestore-rules`.

## The four kinds of function

| Kind | Count (approx.) | Where | Export style |
|------|-----------------|-------|--------------|
| Callable `onCall<Req, Res>` | ~30 | `https/<area>/<action>.ts` | `export default onCall(...)`, registered as `https_<dir>_<file>` |
| REST app `createHttpApp()` + `onRequest` | ~25 | `https/{stripe,pandadoc,mailgun,algolia,firebase}/*.ts` | `export default onRequest(opts, app)`, registered camelCase (`stripeCustomers`) |
| Raw webhook `onRequest` | 3 | `https/stripe/events.ts`, `https/mailgun/events.ts`, `https/pandadoc/notify.ts` | `stripeEvents`, `mailgunEvents`, `https_pandadoc_notify` |
| Background triggers | ~75 | `firestore/<collection-dir>/{create,update,write,delete}.ts`, `pubsub/`, `auth/`, `database/` | named `export const`, registered as a namespace group |

**New request/response work is an `onCall` callable** — it gets auth, CORS and JSON for free,
throws `HttpsError`, and the frontend calls it with
`httpsCallable<Req, Res>(getFunctions(), 'https_<dir>_<file>')` from `firebase/functions`
(real call sites: `app/models/user.ts`, `app/services/tma-groups.ts`, `app/routes/client.ts`).
Use `createHttpApp` only when an Ember Data model must load through `app/adapters/firebase.ts`
(the export name must equal `FirebaseAdapter.pathForType(modelName)`; see
`reference/01-layout-and-registration.md`).

## Rules for new functions

1. One function per file under the right `functions/src/<kind>/<dir>/` folder; callables and
   apps use `export default`, triggers use named `export const` (several per file is normal).
2. Register it in `functions/src/index.ts` — import and add to the `export { … }` list — or it
   never deploys. Removing an export there deletes the deployed function on the next release.
3. Read data through `functions/src/models/*.ts` with `.withConverter(converter(Model))`.
4. Authorize from the Firestore user doc (`users/{uid}.permission.isAdmin`, ownership checks),
   never from custom claims.
5. Config comes from `process.env.*` (`functions/.env`, `.env.default`, `.env.local`); there is
   no `defineSecret`/`defineString` in A3. Name variables only — never paste their values.
6. Make background work idempotent: triggers can be delivered twice (see ref 04).
7. Add a mocha test under `functions/src/tests/**` and import it in `functions/src/tests/index.ts`.
   Never run tests, builds, or emulators locally — CI (`Test (Functions)`) runs them on the PR.

## Deploy (human-run, for context only)

Agents never deploy. A maintainer publishes a GitHub release; `.github/workflows/deploy.yml`
then runs `firebase deploy --non-interactive --force` (everything in `firebase.json`: Firestore,
Storage and RTDB rules, Firestore indexes, functions — `--force`
deletes any deployed function whose export is gone from `index.ts`), deploys the frontend to
Netlify, and posts the release notes to Microsoft Teams. There is no staging project.
`firebase.json` excludes `lib/tests` and `lib/scripts` from the upload; `functions/src/scripts/`
holds one-off maintenance scripts that are not deployed.

## Further reading

- Functions v2 reference: https://firebase.google.com/docs/reference/functions/2nd-gen/node/firebase-functions
- Callable functions: https://firebase.google.com/docs/functions/callable
- Environment configuration (`.env` files): https://firebase.google.com/docs/functions/config-env
- firebase-functions-test: https://firebase.google.com/docs/functions/unit-testing
