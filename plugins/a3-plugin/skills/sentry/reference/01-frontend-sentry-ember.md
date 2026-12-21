## Frontend — @sentry/ember 10

### Initialization (`app/app.ts`)

Sentry is initialized once, at module load, after `loadInitializers`, and only in production
builds. There is no Sentry initializer and no dedicated Sentry service.

```ts
import { init, replayIntegration } from '@sentry/ember';

if (config.environment === 'production') {
  init({
    ...config['@sentry/ember'].config,
    integrations: [
      replayIntegration({
        networkDetailDenyUrls: [/firebasestorage\.googleapis\.com/],
      }),
    ],
    beforeSend: scrubEvent,
    beforeSendTransaction: scrubEvent,
    beforeBreadcrumb: scrubBreadcrumb,
  });
}
```

`config['@sentry/ember'].config` comes from `config/environment.js` and sets (by name):
`dsn`, `release` (`${pkg.version}+${sha}`), `environment`, `tracesSampleRate`,
`maxValueLength: 500` (so a Firestore "create index" link fits), `replaysSessionSampleRate`,
`replaysOnErrorSampleRate`, and `ignoreErrors: ['ability-denied']`. The config type lives in
`app/config/environment.ts`.

### URL scrubbing

`app/app.ts` defines `SECRET_PARAMS = ['t', 'token']` (`t` is a pURL recipient's link token,
`token` a Firebase Storage download token). `scrubEvent` rewrites `event.request.url`;
`scrubBreadcrumb` rewrites the `to`, `from`, and `url` fields of breadcrumb data. Values become
`[redacted]`. If a feature puts a new credential in a query string, add the param name to
`SECRET_PARAMS`.

### Session Replay and `sentry-block`

`maskAllText` does not touch attribute values, so elements whose `href`/`data` can carry a
tokenized download URL wear `class="sentry-block"`. Real examples:
`app/components/download-button.gts`, `app/components/download-link.gts`,
`app/components/file-inspector.gts`. Don't use a `[data-test-*]` selector for this:
ember-test-selectors strips those from production builds.

### User scope (`app/services/current-user.ts`)

After the signed-in user's record loads, `identify()` does:

```ts
import { getCurrentScope } from '@sentry/ember';

const scope = getCurrentScope();
scope.setUser({ id: id ?? undefined, email });
```

Don't set the user anywhere else.

### Where the frontend captures

| Site | What it does |
|------|--------------|
| `app/routes/application.ts` `error` action | `captureException(error)` for any route error that bubbles up (except transitions to `session`) |
| `app/utils/form-decorators.ts` `@notify` | `captureException(error)` before showing the danger flash, so every `@notify`-decorated save/delete reports failures automatically |
| Components/services with their own `try/catch` | `captureException(error)` then handle the UI state (e.g. `app/components/address-validator.gts`) |
| `app/routes/tma/memberships/index.ts`, `app/routes/tma-admin/agents/index.ts` | `captureMessage(…, 'warning')` when a capped query may be under-reporting (non-fatal) |

A method decorated with `@notify` already reports; don't add another `captureException`
inside it. A route under `tma/` that throws is handled by `app/templates/tma/error.gts`, which
renders `<AccessDenied />` for `'ability-denied'` instead of bubbling to the application route.

### API used in A3

Only these `@sentry/ember` exports appear in `app/`: `init`, `replayIntegration`,
`captureException`, `captureMessage`, `getCurrentScope`. Prefer them over anything else.
