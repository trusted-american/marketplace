---
name: intercom
description: Intercom Messenger in A3 — @intercom/messenger-js-sdk 0.0.18 booted once, anonymously, at app load in app/app.ts (skipped on /contact-forms/). No user identification, no Intercom service, no route tracking
version: 0.2.0
---

# Intercom Messenger — A3 Reference

## What A3 actually does

A3 loads the Intercom chat widget with a single call at module load in `app/app.ts`.
That is the entire integration:

```ts
import Intercom from '@intercom/messenger-js-sdk';

// Intercom reports the page URL to a third party, and the public contact form
// carries a recipient's link token in its own.
if (!location.pathname.startsWith('/contact-forms/')) {
  Intercom({ app_id: config.intercom });
}
```

- **Anonymous.** Only `app_id` is passed. No `user_id`, `email`, `name`, `user_hash`, or
  company data is sent, and nothing calls `update()` on login, logout, or route change.
- **Every environment.** `ENV.intercom` (the workspace app id, a string; typed in
  `app/config/environment.ts`) is set at the top level of `config/environment.js`, not inside an
  environment block, so the widget also boots in development and test builds. Only Sentry is
  production-gated in `app/app.ts`; Intercom is not.
- **Skipped on `/contact-forms/`.** The public `client-form` route
  (`/contact-forms/:client_form_id` in `app/router.ts`) puts a recipient's link token in its URL, and Intercom would report that URL to a third party. The check runs once,
  at boot, against the landing path: a session that starts elsewhere and later navigates to a
  contact form already has the widget.
- **No wrapper.** There is no `app/services/intercom.ts`, no initializer, and no other import
  of the SDK anywhere in `app/`.

## Changing it

- Keep the `/contact-forms/` guard (and extend it) for any new public route whose URL carries
  a token. The same reasoning drives the URL scrubbing in the Sentry init right above it (see
  the `sentry` skill).
- Identifying users would send PII to Intercom and needs a product decision first. If a task
  asks for it, the SDK exports `update(...)`, `shutdown()`, `show()`, `hide()`,
  `showNewMessage(...)`, `trackEvent(...)`, and `onUnreadCountChange(...)` alongside the default
  `Intercom(...)` export (see `node_modules/@intercom/messenger-js-sdk/dist/index.d.ts`).
  Identity verification needs a server-computed `user_hash`, which A3 has no function for.
- Don't copy the app id value into code or docs: read it from `config.intercom`.
