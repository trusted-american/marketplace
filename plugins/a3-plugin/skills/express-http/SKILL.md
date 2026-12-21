---
name: express-http
description: A3's createHttpApp Express 5 pattern for Cloud Functions — createHttpApp(options?: { disableAuthentication }) with CORS + Firebase ID-token auth that loads users/{uid} into res.locals.authUser, typed app.get/post routes, HttpStatus responses, JSON:API documents for Ember Data adapters, export default onRequest(opts, app), camelCase export names matching FirebaseAdapter.pathForType, and why webhooks are separate raw onRequest functions
version: 0.2.0
---

# createHttpApp — Express REST apps on Cloud Functions

~25 functions in `functions/src/https/{stripe,pandadoc,mailgun,algolia,firebase}/` are small
Express 5 apps built by `createHttpApp()` (`functions/src/utils/create-http-app.ts`) and served
by `onRequest`. They exist so Ember Data models (`stripe/*`, `pandadoc/*`, `mailgun/*`,
`algolia/api-key`, `firebase/user`) can load through `app/adapters/firebase.ts`.

**For new request/response work that isn't an Ember Data model, write an `onCall` callable
instead** (see the `cloud-functions` skill). Webhooks are not createHttpApp apps either.

## What `createHttpApp` does (the whole utility)

```ts
export interface Locals {
  authUser: UserModel;
}

interface Options {
  disableAuthentication: boolean;
}

export function createHttpApp(options?: Options): Express {
  const app = express();
  app.use(cors({ origin: true }));
  // authenticate middleware:
  //  - no Authorization header + disableAuthentication → next() with no authUser
  //  - header must be `Bearer <Firebase ID token>`, else 401
  //  - getAuth().verifyIdToken(token) → reads users/{uid} via converter(UserModel)
  //  - missing user doc or bad token → captureException + 401
  //  - res.locals.authUser = { ...user, id }; Sentry scope.setUser({ id, email })
  app.use(authenticate);
  return app;
}
```

That's all: no router argument, no `basePath`, no body parser (Cloud Functions already parses
JSON into `req.body` and keeps `req.rawBody`), no error middleware, no role middleware. There
are no `utils/auth-middleware.ts`, `requireRole`, `utils/errors.ts` or `utils/validate.ts` files.

## Writing a route

```ts
import { captureException } from '@sentry/node';
import { onRequest } from 'firebase-functions/v2/https';
import type { SingleResourceDoc } from 'jsonapi-typescript';
import Mailgun from 'mailgun.js';
import type MailgunDomainModel from '../../models/mailgun/domain.js';
import { type Locals, createHttpApp } from '../../utils/create-http-app.js';
import HttpStatus from '../../utils/http-status.js';

const app = createHttpApp();

app.get<
  { id: string },                                    // params
  SingleResourceDoc<'mailgun/domains', Omit<MailgunDomainModel, 'start' | 'end' | 'stats'>>, // response body
  unknown,                                           // request body
  unknown,                                           // query
  Locals                                             // res.locals
>('/:id', async (req, res) => {
  const { authUser } = res.locals;
  const { id } = req.params;

  if (!id) {
    res.sendStatus(HttpStatus.NOT_ACCEPTABLE);
    return;
  }
  if (!authUser.permission.isAdmin) {
    res.sendStatus(HttpStatus.FORBIDDEN);
    return;
  }

  try {
    const mg = new Mailgun(FormData).client({ username: 'api', key: process.env.MAILGUN_API_KEY! });
    const attributes = (await mg.stats.getDomain(process.env.MAILGUN_DOMAIN!, {
      event: ['accepted', 'delivered', 'opened', 'failed'],
    })) as MailgunDomainModel;
    res.send({ data: { type: 'mailgun/domains', id, attributes } });
  } catch (error) {
    captureException(error);
    res.sendStatus(HttpStatus.INTERNAL_SERVER_ERROR);
  }
});

export default onRequest(app);
```
(condensed from `functions/src/https/mailgun/domains.ts`)

Conventions:
- One app per file, routes declared directly on `app` (`app.get/post/put/delete`), paths
  relative to the function: `'/'` (list/create), `'/:id'`, sub-resources like `'/:id/download'`
  (`pandadoc/documents.ts`).
- Always pass the five generics `<Params, ResBody, ReqBody, Query, Locals>` so `req` and
  `res.locals.authUser` are typed. Body/query types come from the SDK (`Stripe.InvoiceCreateParams`)
  or a local interface.
- Authorize inline from `authUser` (`authUser.permission.isAdmin`, `authUser.id === user`,
  `authUser.stripeAccount === account`). Respond with `res.sendStatus(HttpStatus.X)` and `return`.
- Wrap every SDK/network call in `try`/`catch` → `captureException(error)` → a status code.
  Express 5 also turns an unhandled rejection into a 500, but don't rely on it.
- `HttpStatus` is the enum in `functions/src/utils/http-status.ts` (`OK`, `NOT_ACCEPTABLE`,
  `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `BAD_REQUEST`, `INTERNAL_SERVER_ERROR`, …).
- Options: `const RUNTIME_OPTS: HttpsOptions = { minInstances: 1 }; export default onRequest(RUNTIME_OPTS, app);`
  only where latency matters; `onRequest({ timeoutSeconds: 300 }, app)` for slow reports.

## Response shapes

| App family | Shape | Frontend serializer |
|------------|-------|---------------------|
| `mailgun*`, `pandadoc*`, `algoliaApiKeys`, `firebaseUsers` | JSON:API: `{ data: { type, id, attributes } }` or `{ data: [...] }`, typed with `SingleResourceDoc` / `CollectionResourceDoc` from `jsonapi-typescript`; `type` is the Ember model name (`'pandadoc/document'`) | `app/serializers/firebase.ts` (`JSONAPISerializer`; builds relationship links) and subclasses `mailgun.ts`, `pandadoc.ts` |
| `stripe*` | Raw Stripe objects / `Stripe.ApiList<T>` | `app/serializers/stripe.ts` (`JSONSerializer`, underscored keys, `has_more` → `meta.hasMore`) |

Binary downloads set headers and `res.send(buffer)` — `pandadoc/documents.ts` `GET /:id/download`
exposes `Content-Disposition` via `Access-Control-Expose-Headers`.

## Export name ↔ Ember model

Register the default export in `functions/src/index.ts` under the camelCase name that
`FirebaseAdapter.pathForType` produces (`/` → `-`, camelize, pluralize):
`pandadoc/document` → `pandadocDocuments`, `stripe/checkout/session` → `stripeCheckoutSessions`,
`algolia/api-key` → `algoliaApiKeys`. Add the matching model, adapter (extend
`app/adapters/firebase.ts` or the integration adapter) and serializer on the frontend.

## `disableAuthentication`

`createHttpApp({ disableAuthentication: true })` lets requests **without** an `Authorization`
header through with no `authUser` (a header that is present is still verified). Used by
Stripe apps that anonymous checkout/payment pages call: `stripe/{checkout/sessions,customers,
invoices,payment-intents,prices,promotion-codes,subscriptions}.ts`. `Locals.authUser` is still
typed as non-optional, so in these apps check `res.locals.authUser` exists before reading it.
Prefer an
unauthenticated `onCall` with a link token for new anonymous flows.

## Webhooks are not createHttpApp apps

Third-party webhooks are standalone `onRequest(async (req, res) => …)` functions without the
auth middleware: `stripeEvents` (`https/stripe/events.ts`, verifies
`stripe.webhooks.constructEvent(req.rawBody, signature, process.env.STRIPE_WEBHOOK_SECRET)`),
`mailgunEvents` (`https/mailgun/events.ts`) and `https_pandadoc_notify` (`https/pandadoc/notify.ts`).
Their verification is a maintainer decision (#2325). Don't change it unless the task is
exactly that.

## Testing

`functions/src/tests/utils/http-app.ts`: `serve(fn)` runs the exported function on a local port,
`seedCaller({ stripeAccount, permission })` creates a user doc + Auth account + ID token,
`call(url, { method, token, body })` returns the status. Example:
`functions/src/tests/https/stripe/balances-test.ts`. Register the test in
`functions/src/tests/index.ts`; CI runs it (never locally).

## Further reading

- Express 5 routing and async errors: https://expressjs.com/en/guide/routing.html
- `onRequest` with Express: https://firebase.google.com/docs/functions/http-events
