---
name: firebase-gcp
description: Firebase and Google Cloud reference for A3 — firebase-admin 13 Firestore (A3's ~90 flat camelCase collections, models + converter, queries, batches, transactions, indexes), Admin Auth (no custom claims — authz is users/{uid}.permission; blocking functions; admin-only registration; impersonation tokens), Cloud Storage paths and rules, Realtime Database presence, FCM, emulator ports/projects, rules unit tests on demo-rules, and the scheduled Firestore backup
version: 0.3.0
---

# Firebase & GCP Reference

`firebase-admin` 13 (modular imports: `firebase-admin/app`, `/firestore`, `/auth`,
`/storage`, `/messaging`) is imported by ~140 non-test files in `functions/src`. This skill
covers how A3 uses Firebase itself; Cloud Functions triggers, options, and the deploy flow
live in the `cloud-functions` skill; rule syntax and helpers live in `firestore-rules`.

## How to use this skill

This file is an **index**. Detail lives in `reference/` — read only the file your task
needs, then stop.

| File | Covers |
|------|--------|
| `reference/02-cloud-firestore-admin-sdk.md` | A3 collection list, backend models + `converter`, query/write/transaction cheat sheet, indexes, backup |
| `reference/03-firebase-authentication-admin-sdk.md` | A3 auth model (permission doc, no custom claims), blocking functions, register/impersonate callables, frontend auth flow, MFA |
| `reference/04-cloud-storage-admin-sdk.md` | Storage path convention, `storage.rules`, frontend `uploadFile`, path vs download-URL storage, backend bucket ops |
| `reference/06-security-rules-testing.md` | The real rules test harness (`functions/src/tests/rules/setup.ts`, project `demo-rules`) |

## A3 Firebase at a glance

| Thing | A3 reality | Where |
|---|---|---|
| Project | Single project `taia-brokers-prod` (no staging project) | `.firebaserc` |
| Firestore | ~90 flat, camelCase top-level collections; relations stored as `DocumentReference` | `firestore.rules`, `functions/src/models/*.ts` |
| Indexes | ~500 composite indexes, all `COLLECTION` scope (no collection-group queries anywhere) | `firestore.indexes.json` |
| Auth | Email/password + optional SMS second factor; self sign-up blocked; no custom claims | `functions/src/auth/*`, `app/services/session.ts` |
| Authz | `users/{uid}.permission.*` booleans (`isAdmin`, `isSuper`, `can…`) read by rules, callables and `createHttpApp` | `functions/src/models/permission.ts` |
| Storage | Objects under `<collection>/<docId>/…`, default bucket | `storage.rules`, `app/models/file.ts` |
| Realtime Database | Presence only (`/status/{uid}`), mirrored into Firestore `status` | `database.rules.json`, `functions/src/database/status/write.ts` |
| FCM | Desktop push from the `notifications` create trigger | `functions/src/firestore/notifications/create.ts` |
| Scheduler | Six `onSchedule` jobs in `functions/src/pubsub/` (America/Los_Angeles) | see `cloud-functions` skill |
| Backups | Daily Firestore export, 19:00 America/Los_Angeles, all collections | `functions/src/pubsub/backup-firestore.ts`, `functions/FIRESTORE_BACKUP.md` |
| Config | `process.env.*` from `functions/.env*` — names only; see `cloud-functions` ref 04 | `functions/.env`, `.env.default`, `.env.local` |

Firebase is initialized once, with no arguments, at the top of `functions/src/index.ts`
(`initializeApp()`), then each module calls `getFirestore()` / `getAuth()` / `getStorage()`
where it needs them.

## Backend conventions (summary)

- **Typed reads/writes**: every collection has a model class in `functions/src/models/` and
  is accessed through `converter(Model)` from `functions/src/utils/converter.ts`:
  ```typescript
  import { getFirestore } from 'firebase-admin/firestore';
  import UserModel from '../../models/user.js';
  import converter from '../../utils/converter.js';

  const doc = await getFirestore()
    .collection('users')
    .withConverter(converter(UserModel))
    .doc(uid)
    .get();
  const user = doc.data(); // UserModel (with `id`) | undefined
  ```
- **Base fields**: `BaseModel` (`models/base.ts`) carries `createdAt`, `createdBy`,
  `modifiedAt`, `modifiedBy`; the rules' `baseCreate()`/`baseUpdate()` enforce them on
  client writes. Server writes use `FieldValue.serverTimestamp()`.
- **Audit trail**: the `events` collection (`models/event.ts`), written by the `createEvent`
  exports of the update triggers. There is no `activities` collection.
- **Notifications**: `createNotification` / `createMultipleNotifications` /
  `createMessage` in `functions/src/utils/notifications.ts`.
- **ESM**: Node 22, `"type": "module"`, NodeNext — relative imports end in `.js`.

## Emulators

From `firebase.json` (`singleProjectMode: true`):

| Emulator | Port |
|---|---|
| Functions | **5002** |
| Firestore | 8080 |
| Auth | 9099 |
| Realtime Database | 9000 |
| Pub/Sub | 8085 |
| Storage | 9199 |
| UI | enabled (default port) |

- Emulator project id is **`demo-project`** (`pnpm start`, `test:app`, `test:functions` all
  pass `--project demo-project --import=./emulator-data`). Rules unit tests use their own
  project id, **`demo-rules`**.
- Frontend: `config/environment.js` → `ENV['ember-cloud-firestore-adapter']` holds the
  Firebase config and per-service emulator `{ hostname, port }` (functions 5002); the
  `development` and `test` environments (`setConfig()`) switch `projectId` to
  `demo-project`, and `production` sets every emulator to `null`. RTDB is connected separately in
  `app/services/current-user.ts` (`connectDatabaseEmulator(getDatabase(), 'localhost', 9000)`).
- Callable/HTTP base URL in dev: `http://localhost:5002/demo-project/us-central1/<export>`
  (see `app/adapters/firebase.ts`).
- Functions tests set `FIRESTORE_EMULATOR_HOST` / `FIREBASE_AUTH_EMULATOR_HOST` and call
  `initializeApp({ projectId: 'demo-project' })` in `functions/src/tests/index.ts`.
- Plugin policy: agents never start emulators or run tests locally — CI runs
  `pnpm test:app` / `pnpm test:functions` under `firebase emulators:exec`.

## Realtime Database presence

The only RTDB use in A3:

1. `app/services/current-user.ts` (`setupPresence`) listens to `.info/connected`, registers
   `onDisconnect(ref(db, '/status/<uid>')).set({ state: 'offline', updatedAt: serverTimestamp() })`,
   then sets `{ state: 'online', … }`.
2. `database.rules.json` allows writes (no reads) under `status/$status`.
3. `functions/src/database/status/write.ts` — `onValueWritten('/status/{uid}')` (export
   `database_status_write.onUserStatusChanged`) re-reads the node, drops stale events, and
   copies the value into Firestore `status/{uid}` (admin-only in `firestore.rules`).

Don't add new RTDB paths for app data; use Firestore.

## Backup

`functions/src/pubsub/backup-firestore.ts` (`pubsub_backup_firestore.backupFirestore`):
`onSchedule({ schedule: 'every day 19:00', timeZone: 'America/Los_Angeles', retryCount: 2 })`,
calls `new v1.FirestoreAdminClient().exportDocuments({ name, outputUriPrefix, collectionIds: [] })`
(empty list = every collection) into `gs://backup-taia-brokers-prod/cloud-firestore/YYYY-MM-DD`.
It starts the export and returns; it doesn't wait. Operations notes and the restore
procedure are in `functions/FIRESTORE_BACKUP.md` (its code excerpt is slightly older than
the `.ts` file — the `.ts` file wins).

## Further reading

- Admin SDK reference: https://firebase.google.com/docs/reference/admin/node
- Firestore: https://firebase.google.com/docs/firestore
- Auth Admin: https://firebase.google.com/docs/auth/admin
- Blocking functions: https://firebase.google.com/docs/auth/extend-with-blocking-functions
- Storage Admin: https://firebase.google.com/docs/storage/admin/start
- Emulator Suite: https://firebase.google.com/docs/emulator-suite
- Export/import: https://firebase.google.com/docs/firestore/manage-data/export-import
