## Shared utils and integration patterns

Reuse these before writing anything new. All live in `functions/src/utils/` and are imported
with a `.js` suffix.

### Audit trail — the `events` collection

There is no `activities` collection (removed in #2324). Change history goes to `events`
(`models/event.ts`), written in three ways:

- `createEvent` exports in `firestore/{agencies,clients,contracts,enrollments,users}/update.ts`:
  serialize before/after → `diff(after, before)` (deep-object-diff) →
  `deleteUndefinedProperties` → bail unless a `TRACKED_ATTRIBUTES` key changed → `add` an
  `EventModel` with `isChange: true`, a `description`, the diff as `content`, the subject
  reference set and every other reference `null`. See the `deep-object-diff` skill.
- `https/mailgun/events.ts` writes one event per Mailgun delivery event (`isChange: false`),
  linked to the `message` or `statement` named in the email's `v:type`/`v:id` variables.
- Copy the full null-filled reference list from an existing writer; the converter does not
  default missing fields.

### Notifications, messages and email

| Helper | Does |
|--------|------|
| `createNotification(userRef, title, body, bodyHTML, targetKey, targetRef, targets?)` / `createMultipleNotifications(userRefs, …)` (`utils/notifications.ts`) | Adds `notifications` docs with every target ref null-filled; `targets` sets extra refs and drops `undefined` |
| `notifications/create.ts` `notifyChannels` | Fans each new notification out to FCM desktop push, an email (by creating a `messages` doc) and mobile, per `user.preference.enable*Notifications` |
| `createMessage(userRef, to, cc, bcc, subject, body)` (`utils/notifications.ts`) | Adds a `messages` doc with `status: 'scheduled'`, `isAutomated: true`, greeting + `INFO_NAME` sign-off |
| `messages/write.ts` `publish` | Sends `scheduled` messages through `sendEmail` once (`claimSend`) |
| `sendEmail({ to, cc, bcc, replyTo, vars, files, subject, html, text, isAlternateFrom, disableClickTracking })` (`utils/send-email.ts`) | Mailgun send from `EMAIL_NOREPLY` on `MAILGUN_DOMAIN`; inline HTML, no stored templates |
| `emailButton(url, label)`, `emailFallbackLink(url)` (`utils/email-button.ts`), `escapeHtml` (`utils/escape-html.ts`) | Safe email HTML — escape every user-editable value |
| `hasDisabledEmails()` (`utils/current-organization.ts`) | Org-level kill switch some email triggers check first |
| `t(str, params)` (`utils/intl.ts`) | `{name}` interpolation for backend strings (throws on a missing key) |

Admin fan-out pattern (`firestore/inquiries/create.ts`): query
`users` where `permission.isAdmin == true` and the matching `preference.new…Notification == true`,
then `createMultipleNotifications(refs, t(STRINGS.title), t(STRINGS.body), null, 'inquiry', doc.ref)`.

### Search (Algolia)

`updateIndex(indexName, change, { omitKeys? })` / `updateIndexPartial(...)` (`utils/search.ts`)
— called by the `updateSearchCache` trigger in `firestore/{agencies,carriers,clients,
enrollment-files,enrollments,groups,statement-files,statements,users}/write.ts`. Prefixes the
index with `ALGOLIA_PREFIX`, deletes on delete **or** `isArchived === true`, serializes with
`expandRefs`. See the `algolia` skill.

### Data helpers

| Helper | Use |
|--------|-----|
| `converter(Model)` | Typed reads/writes (always) |
| `serialize(data, { dateFormat, expandRefs })` | Timestamps → Date/string/seconds, refs → ids or embedded objects (search, diffs) |
| `deepEqual(a, b)` | Firestore-aware equality for no-change guards |
| `normalize(str)` | `*_normalized` fields for case-insensitive queries |
| `writeBatch(docs, data)` | Batched writes over the 500-op limit |
| `chunk`, `timestamp`, `download`, `deleteUndefinedProperties` | Small helpers |
| `export.ts` | CSV/XLSX export machinery used by `firestore/exports/write.ts` |

### Third parties from functions

| Service | Entry points | Config (names only) |
|---------|--------------|---------------------|
| Stripe (stripe 15.12, pinned API version — pass no `apiVersion`) | `utils/stripe.ts` default export; `https/stripe/**`; `firestore/users/{create,update}.ts`; TMA utils | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_*_PRODUCT_ID`, `TMA_PRODUCT_ID` |
| Mailgun (mailgun.js 12) | `utils/send-email.ts`; `https/mailgun/{domains,messages,events}.ts` | `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `EMAIL_*` |
| Algolia (algoliasearch 5) | `utils/search.ts`; `https/algolia/api-keys.ts` (`generateSecuredApiKey`) | `ALGOLIA_APPID`, `ALGOLIA_APIKEY`, `ALGOLIA_SEARCHKEY`, `ALGOLIA_PREFIX` |
| PandaDoc (pandadoc-node-client 6) | `utils/pandadoc.ts` (`createConfiguration`); `https/pandadoc/*` | `PANDADOC_API_KEY` |
| Zoho Campaigns | `utils/zoho.ts` `updateZohoClient(fields, context)` (OAuth refresh-token flow + `listsubscribe`), called by `firestore/enrollments/write.ts` `syncZohoMembership` | `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET`, `ZOHO_REFRESH_TOKEN`, `ZOHO_TMA`, `ZOHO_TMA_LIST` |
| MediZues | `firestore/clients/write.ts` `updateMediZues` — `fetch` POST of DOB + MBI when either changes | `MEDIZUES_URL`, `MEDIZUES_API_KEY` |
| OpenAI (openai 5) | `https/openai/responses.ts` only (`openaiResponses` callable, Responses API) | `OPEN_AI_KEY` |
| Firebase Cloud Messaging | `getMessaging().send` in `firestore/notifications/create.ts` | — |

Patterns: construct SDK clients inside the call (or in a tiny shared module like
`utils/stripe.ts`); plain `fetch` is fine for small REST APIs (Zoho, MediZues, Mailgun message
lookup); check `response.ok`; wrap with `captureException`. There is no `form-data` package —
mailgun.js is constructed with the Node 22 global: `new Mailgun(FormData)`.

### TMA membership, commission and payout domain

Trusted Medicare Answers memberships are sold through Stripe subscriptions; agents are Stripe
Connect accounts paid by transfers. Start from these files and read them — the rules are
documented in their comments and tests:

- Callables: `https/tma-memberships/{agent-checkout,agent-send,group-checkout,payment-update,cancel-immediately}.ts`
  (shared bits in `_shared.ts`), `https/memberships/{checkout-sessions,group-subscriptions}.ts`,
  `https/purls/{create,get}.ts`, `https/client-form-recipients/*`, `https/groups/*`.
- Webhook: `https/stripe/events.ts` (`invoice.paid` → agent transfer + referral slice with
  idempotency keys, subscription status → enrollments, disputes/refunds).
- REST: `https/stripe/{commissions,payouts,balances,transfers,…}.ts`.
- Utils: `tma-membership.ts`, `tma-group-membership.ts`, `tma-payment-update.ts`,
  `tma-subscription-ended.ts`, `tma-commissions.ts`, `tma-audit.ts` (`recordTmaEvent`),
  `membership.ts`, `membership-contract.ts`, `group-access.ts`, and `stripe-*.ts`
  (accounts, transfers, payouts, commissions export, customer access, subscription wire shape).
- Tests: `tests/https/{stripe,tma-memberships,memberships}/*`, `tests/utils/{stripe,tma}-*-test.ts`.

The `stripe` skill covers this domain in more depth.
