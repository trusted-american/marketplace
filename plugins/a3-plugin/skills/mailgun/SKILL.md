---
name: mailgun
description: Mailgun email in A3 (mailgun.js 12, backend only) — sendEmail() in functions/src/utils/send-email.ts with inline HTML, the messages/statements outbox triggers guarded by claimSend, notifications fanned out to email, the mailgunEvents webhook that writes events records, and the admin mailgunDomains/mailgunMessages endpoints
version: 0.2.0
---

# Mailgun in A3

All sending happens in Cloud Functions with `mailgun.js` ^12 (`functions/package.json`). The
frontend only imports mailgun.js **types** (`app/models/{event,message,statement}.ts`,
`app/models/mailgun/domain.ts`). There are no stored Mailgun templates, no `form-data` package
and no email-queue collection beyond `messages`.

| File | Role |
|------|------|
| `functions/src/utils/send-email.ts` | `sendEmail(envelope)` — the only Mailgun send |
| `functions/src/firestore/messages/write.ts` | `publish`: sends `messages` docs in status `scheduled` |
| `functions/src/firestore/statements/write.ts` | `publish`: emails commission statements in status `initiated` |
| `functions/src/utils/notifications.ts` | `createMessage(...)` writes a `scheduled` message; `notifyChannels` (`firestore/notifications/create.ts`) does the same for users with email notifications on |
| `functions/src/https/mailgun/events.ts` | `mailgunEvents` webhook → `events` records |
| `functions/src/https/mailgun/domains.ts` | `mailgunDomains` `GET /:id` — domain stats (admin) |
| `functions/src/https/mailgun/messages.ts` | `mailgunMessages` `GET /:id` — a stored message, id = base64 of Mailgun's storage URL (admin) |
| `functions/src/tests/utils/mailgun-stub.ts` | `stubMailgun()` for tests |

Env names (values live in `functions/.env*` — never copy them): `MAILGUN_API_KEY`,
`MAILGUN_DOMAIN`, `EMAIL_NOREPLY`, `EMAIL_SUPPORT`, `EMAIL_STATEMENTS`, `INFO_NAME`.

## `sendEmail`

```ts
import sendEmail from '../../utils/send-email.js';

await sendEmail({
  to,                      // string | string[] (arrays are comma-joined)
  cc, bcc,                 // optional
  replyTo,                 // optional → h:Reply-To
  vars: { type: 'message', id: after.id },   // → v:type / v:id, echoed back by the webhook
  files,                   // download URLs (fetched to tmp) or FileLike objects
  subject,
  html,                    // inline HTML string
  text,                    // plain-text part; set it when the mail carries a link to act on
  isAlternateFrom: true,   // sender name "Trusted Medicare Answers" instead of INFO_NAME
  disableClickTracking: true, // o:tracking-clicks=no — for one-time payment links
});
```

Internals: `new Mailgun(FormData)` (Node 22 global `FormData`) →
`mailgun.client({ username: 'api', key: process.env.MAILGUN_API_KEY! })` →
`mg.messages.create(process.env.MAILGUN_DOMAIN!, { from, 'h:sender': from, … })`, with
`from = "<name> <EMAIL_NOREPLY>"`. It throws on failure; callers `captureException` and mark the
doc `error`.

HTML rules: build it inline in the trigger/callable (see the `template()` helper in
`firestore/messages/write.ts`), escape every user-editable value with `escapeHtml`
(`utils/escape-html.ts`), and use `emailButton(url, label)` / `emailFallbackLink(url)`
(`utils/email-button.ts`) for calls to action. TMA payment-link mails
(`https/tma-memberships/{agent-send,payment-update}.ts`) set both `isAlternateFrom` and
`disableClickTracking`.

## Sending from a new feature

Prefer the outbox over calling `sendEmail` directly from a trigger:

1. Write a `messages` doc (`createMessage(userRef, to, cc, bcc, subject, bodyHtml)` or a
   notification with email on) — it is auditable and shows in the UI.
2. `messages/write.ts` `publish` claims it with `claimSend(after.ref, 'scheduled')` (a transaction
   that flips the status to `sending`), sends, then sets `completed` + `sentAt` or `error`.

Call `sendEmail` directly only where the existing code does (callables that must report success
synchronously, scheduled reminders, the Stripe webhook). If you add another status-driven sender,
guard it with `claimSend` — triggers are delivered at least once. Check `hasDisabledEmails()`
(`utils/current-organization.ts`) where the existing sibling triggers do.

## Webhook — `mailgunEvents`

`https/mailgun/events.ts` is a raw `onRequest` (not `createHttpApp`). It reads
`body['event-data']`, answers `NOT_ACCEPTABLE` if missing, and writes an `EventModel` to `events`
with `isChange: false`, `description: "An email to <recipient> was <event>"`, the full event
as `content`, and `message` or `statement` set from the `v:type`/`v:id` user variables.

**Webhook verification is a maintainer decision** (#2314, #2325). Don't change how
`mailgunEvents` verifies deliveries unless that is the task, and then any signing key must be
provisioned first.

## Admin endpoints and frontend

`mailgunDomains` and `mailgunMessages` are `createHttpApp()` apps (admin only) returning
JSON:API (`type: 'mailgun/domains'` / `'mailgun/messages'`). The frontend loads them as
`mailgun/domain` and `mailgun/message` models through `app/adapters/mailgun.ts` (extends
`FirebaseAdapter`) and `app/serializers/mailgun.ts` (dasherized keys):
`app/routes/admin/settings/messages.ts` (`findRecord('mailgun/domain', '1')`) and
`app/routes/admin/events/event.ts` (`findRecord('mailgun/message', btoa(event.content.storage.url))`).

## Testing

```ts
import { stubMailgun } from '../../utils/mailgun-stub.js';
// stubMailgun(onSend?) patches Mailgun.prototype.client (ESM bindings are read-only), records
// what sendEmail handed to messages.create, and returns the sent list plus a restore function.
```
See its header in `functions/src/tests/utils/mailgun-stub.ts` and its callers under
`functions/src/tests/`. Register new tests in `functions/src/tests/index.ts`; CI runs them.

Docs: https://github.com/mailgun/mailgun.js
