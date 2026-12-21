---
name: sentry
description: Sentry error tracking in A3 — @sentry/ember 10 (frontend, production only, Session Replay with URL scrubbing) and @sentry/node 9 (Cloud Functions, initialized in functions/src/index.ts). captureException in catch blocks, user scope, tags/extra, the TMA audit trail via captureMessage + withScope
version: 0.2.0
---

# Sentry Error Tracking — A3 Reference

A3 reports errors to Sentry from both halves of the app:

| Side | Package (installed) | Initialized in | Enabled when |
|------|---------------------|----------------|--------------|
| Frontend | `@sentry/ember` 10.x | `app/app.ts` (`init` + `replayIntegration`) | `config.environment === 'production'` |
| Backend | `@sentry/node` 9.x (`functions/package.json`) | `functions/src/index.ts` (`init`) | not running in the emulator (`FUNCTIONS_EMULATOR !== 'true'`) |

Roughly 60 frontend files import `@sentry/ember` and roughly 60 files under
`functions/src` import `@sentry/node`. Almost all of them only use `captureException`.

Because Sentry is only enabled in production, `captureException` is a no-op in local dev,
the emulator, and every test run (QUnit and mocha). Never assert on Sentry calls in tests.

## How to use this skill

This file is an **index**. Read the one reference file your task needs, then stop.

| File | Covers |
|------|--------|
| `reference/01-frontend-sentry-ember.md` | `app/app.ts` init, config keys, URL scrubbing + Session Replay, `sentry-block`, user scope, where the frontend captures |
| `reference/02-backend-sentry-node.md` | `functions/src/index.ts` init, user scope in `createHttpApp`, capture patterns for `createHttpApp` routes / `onCall` / triggers / schedules, `recordTmaEvent` audit trail |

## Rules for new code

1. **Import named functions**, never a namespace:
   `import { captureException } from '@sentry/ember';` (frontend) or
   `import { captureException } from '@sentry/node';` (backend). No file in A3 uses
   `import * as Sentry`.
2. **Capture, then respond.** In a backend `catch`, call `captureException(error)` and then
   `res.sendStatus(HttpStatus.*)` (Express apps) or `throw new HttpsError(...)` (callables).
   Re-throw an `HttpsError` you raised yourself before capturing, so expected rejections don't
   reach Sentry (see `functions/src/https/purls/get.ts`).
3. **Expected failures are not errors.** Auth/permission rejections, validation failures, and
   Stripe `resource_missing` probes are answered with a status code and not captured. The
   frontend config already ignores `'ability-denied'` (thrown by routes that fail an ability check).
4. **Add context with the second argument** when it helps triage:
   `captureException(error, { tags: { flow: 'admin-register' }, extra: { uid: id } })`
   (real, `functions/src/https/users/register.ts`).
5. **Never put credentials in a URL that Sentry can see.** Frontend events, transactions, and
   breadcrumbs pass through `scrubEvent` / `scrubBreadcrumb` in `app/app.ts`, which only
   redact the `t` and `token` query params. A new bearer-style query param must be added to
   `SECRET_PARAMS` there. Elements whose `href` carries a download token get
   `class="sentry-block"` so Session Replay doesn't record them.
6. **Don't add**: source-map upload steps, `Sentry.flush()`, `setupExpressErrorHandler`,
   `beforeSend` PII filters, or performance spans. A3 has none of these, and adding them is
   out of scope unless the task asks for it.

## Quick reference

```ts
// frontend
import { captureException, captureMessage } from '@sentry/ember';
captureException(error);
captureMessage('tma/memberships agency scope truncated …', 'warning');

// backend
import { captureException, getCurrentScope } from '@sentry/node';
captureException(error);
captureException(error, { tags: { … }, extra: { … } });
getCurrentScope().setUser({ id, email });   // done for you by createHttpApp

// backend audit trail (TMA memberships)
import { recordTmaEvent } from '../../utils/tma-audit.js';
recordTmaEvent('error', 'Membership Process Error', reason, { clientId, invoiceId });
```

## Config by name (never copy values)

- Frontend: `ENV['@sentry/ember'].config` in `config/environment.js` (DSN, `release` =
  `<package version>+<git sha>`, `environment`, sample rates, `ignoreErrors`).
- Backend: `SENTRY_DSN` in `functions/.env`.
