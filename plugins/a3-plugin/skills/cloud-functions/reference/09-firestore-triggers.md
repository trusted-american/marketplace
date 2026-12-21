## Firestore trigger inventory

Generated from `functions/src/firestore/**` and `functions/src/index.ts` at A3 `ed51c4f2dd`
(~40 files in ~30 directories, ~67 trigger exports). If this disagrees with the repo, the repo
wins — re-list with `ls functions/src/firestore/*/` and `grep "^export const" -r functions/src/firestore`.

Group name in `index.ts` = `firestore_<dir with _>_<op>`; deployed name = `<group>-<export>`.
Collection = camelCase of the directory (`enrollment-log-rows` → `enrollmentLogRows`).

| Directory (collection) | File | Exports (what they do) |
|------------------------|------|------------------------|
| `agencies` | `update.ts` | `createEvent` (diff → `events`) |
| | `write.ts` | `updateSearchCache` |
| `carriers` | `write.ts` | `updateSearchCache`, `setDenormalizedEnrollment` (`2GiB`) |
| `client-mailer-orders` | `create.ts` | `createReceiptNotification`, `createAdminNotifications` |
| `clients` | `create.ts` | `setReferredBy` (links client to referring user via its client form) |
| | `update.ts` | `createEvent` |
| | `write.ts` | `updateSearchCache`, `normalizeFields`, `setDenormalizedEnrollment`, `updateMediZues` |
| `contracts` | `update.ts` | `createEvent` |
| `enrollment-files` | `write.ts` | `updateSearchCache`, `setHasFinalFile` |
| `enrollment-issues` | `create.ts` | `createAdminNotifications` |
| | `write.ts` | `setHasIssues` |
| `enrollment-log-row-files` | `write.ts` | `setHasFile` (**`retry: true`**) |
| `enrollment-log-rows` | `delete.ts` | `cascadeDelete` (**`retry: true`**; deletes matched PDFs + Storage objects) |
| `enrollment-logs` | `delete.ts` | `cascadeDelete` (**`retry: true`**; files then rows) |
| `enrollment-notes` | `write.ts` | `setHasNotes` |
| `enrollments` | `create.ts` | `createReceiptMessage`, `createAdminNotifications`, `setClientStatus` (also exports helper `formatRider`) |
| | `update.ts` | `createStatusMessage`, `createEvent` (also exports helper `shouldNotify`) |
| | `write.ts` | `updateSearchCache`, `setDenormalized`, `normalizeFields`, `setContractDetails`, `setTask`, `setCoverageConflict`, `syncZohoMembership` (also exports helper `hasCoverageConflict`) |
| `event-requests` | `create.ts` | `createAdminNotifications` |
| `exports` | `write.ts` | `initiate` (builds CSV/XLSX export; `8GiB`, `540s`; also exports `secureExportScope`) |
| `groups` | `write.ts` | `updateSearchCache` |
| `inquiries` | `create.ts` | `createAdminNotifications` |
| `licenses` | `create.ts` | `createAdminNotifications` |
| | `write.ts` | `setStatus`, `updateLicenseState` (user's `licensedStates`) |
| `mailer-orders` | `create.ts` | `createReceiptNotification`, `createAdminNotifications` |
| `medicare-kit-orders` | `create.ts` | `createReceiptNotification`, `createAdminNotifications` |
| `messages` | `write.ts` | `publish` (sends `scheduled` messages via Mailgun; `claimSend`) |
| `notifications` | `create.ts` | `notifyChannels` (FCM / email / mobile per user preference) |
| `products` | `write.ts` | `setDenormalizedEnrollment` (`1GiB`) |
| `quotes` | `create.ts` | `createAdminNotifications` |
| `statement-files` | `write.ts` | `updateSearchCache` |
| `statements` | `write.ts` | `updateSearchCache`, `publish` (emails `initiated` statements; `claimSend`) |
| `ticket-messages` | `create.ts` | `setLastMessage` (`_lastMessage` on ticket), `notify` |
| `tickets` | `write.ts` | `notify` (on reassignment) |
| `tma-referrals` | `write.ts` | `setTmaReferralTargets` (**`retry: true`**; maintains `tmaReferralTargets` mirror for rules) |
| `user-files` | `write.ts` | `notify` (file made public) |
| `user-secrets` | `update.ts` | `createAdminNotifications` (diff-based) |
| `users` | `create.ts` | `createStripeCustomer` (sets `users.stripeCustomer`), `createAdminNotifications` |
| | `update.ts` | `updateAuthAccount` (sync Auth email/disabled), `updateStripeCustomer`, `finishContracting`, `createEvent` |
| | `write.ts` | `updateSearchCache`, `setDenormalizedEnrollment` |
| `website-orders` | `create.ts` | `createReceiptNotification`, `createAdminNotifications` |

### Recurring export names (reuse them for the same job)

| Export | Job |
|--------|-----|
| `updateSearchCache` | `updateIndex('<index>', data)` — Algolia sync |
| `createEvent` | Diff + `events` audit record |
| `createAdminNotifications` | Notify admins who opted in via `preference.*Notification` |
| `createReceiptNotification` / `createReceiptMessage` | Receipt email to the agent |
| `setDenormalized*` | Copy display fields onto `enrollments` |
| `normalizeFields` | Maintain `*_normalized` fields |
| `setHas*` | Recompute a boolean flag from child docs |
| `notify` / `publish` | Notifications / outbound email |

### Other background functions

| Group | File | Export | Trigger |
|-------|------|--------|---------|
| `auth_before_user_created` | `auth/before-user-created.ts` | `blockSelfSignUp` | `beforeUserCreated` — rejects all self sign-up |
| `auth_before_user_signed_in` | `auth/before-user-signed-in.ts` | `trackSession` | `beforeUserSignedIn` — records `sessions` |
| `database_status_write` | `database/status/write.ts` | `onUserStatusChanged` | RTDB `onValueWritten('/status/{uid}')` → Firestore `status` |
| `pubsub_backup_firestore` | `pubsub/backup-firestore.ts` | `backupFirestore` | every day 19:00 — export all collections to `gs://backup-taia-brokers-prod` |
| `pubsub_publish_statements` | `pubsub/publish-statements.ts` | `publishStatements` | every day 00:00 |
| `pubsub_refresh_license_statuses` | `pubsub/refresh-license-statuses.ts` | `refreshStatuses` | every day 00:15 |
| `pubsub_email_expiring_subscriptions` | `pubsub/email-expiring-subscriptions.ts` | `sendReminder` | every day 05:30 |
| `pubsub_email_expiring_credentials` | `pubsub/email-expiring-credentials.ts` | `sendReminder` | every day 06:00 |
| `pubsub_send_client_form_recipients` | `pubsub/send-client-form-recipients.ts` | `sendQueued` | every 5 minutes, `maxInstances: 1` |

All schedules use `timeZone: 'America/Los_Angeles'`.
