## Cloud Firestore (Admin SDK) in A3

`firebase-admin` 13 — import everything from `firebase-admin/firestore`
(`getFirestore`, `FieldValue`, `FieldPath`, `Timestamp`, `Filter`, `AggregateField`, `v1`,
and the types). `initializeApp()` runs once in `functions/src/index.ts`; modules just call
`getFirestore()`.

### A3 collections

Every collection is **top-level and camelCase plural**. "Child" data is a sibling collection
holding a `DocumentReference` back to its parent (`clientNotes.client`, `enrollmentFiles.enrollment`),
never a subcollection. The only nested match in `firestore.rules` is `scripts/{script}/children/{child}`.

`firestore.rules` has ~90 top-level `match` blocks (regenerate with
`grep -E "^    match /" firestore.rules`). Grouped:

| Area | Collections |
|---|---|
| Users & org | `users`, `userFiles`, `userNotes`, `userSecrets`, `permissionTemplates`, `sessions`, `status`, `organizations`, `brands`, `signatures`, `messageSignatures` |
| Agencies | `agencies`, `agencyFiles`, `agencyNotes`, `agencySecrets`, `affiliations`, `affiliationFiles`, `affiliationNotes` |
| Carriers & contracting | `carriers`, `carrierAttributes`, `carrierFacts`, `carrierFiles`, `carrierLevels`, `carrierNotes`, `carrierProducts`, `carrierStates`, `products`, `states`, `contracts`, `contractNotes`, `licenses`, `licenseFiles` |
| Clients (contacts) | `clients`, `clientConditions`, `clientFiles`, `clientForms`, `clientFormRecipients`, `clientMedications`, `clientMerges`, `clientNotes`, `clientPharmacies`, `clientProviders`, `purls`, `csvImports` |
| Groups | `groups`, `groupPurchases`, `groupPurchaseWindows` |
| Enrollments | `enrollments`, `enrollmentFiles`, `enrollmentIssues`, `enrollmentIssueFiles`, `enrollmentLogs`, `enrollmentLogRows`, `enrollmentLogRowFiles`, `enrollmentMerges`, `enrollmentNotes` |
| Leads & quotes | `inquiries`, `inquiryEnrollments`, `inquiryNotes`, `quotes` |
| Commissions & money | `statements`, `statementFiles`, `statementNotes`, `transactions`, `subTransactions` |
| TMA referrals | `tmaReferrals`, `tmaReferralTargets` |
| Orders | `businessCardOrders`, `clientMailerOrders`, `logoDesignOrders`, `mailerOrders`, `medicareKitOrders`, `websiteOrders` |
| Messaging & support | `messages`, `messageFiles`, `messageTemplates`, `notifications`, `tickets`, `ticketFiles`, `ticketMessages`, `ticketNotes` |
| Content & marketing | `knowledgeHubCategories`, `learningModules`, `resources`, `marketingEvents`, `eventRequests`, `scripts` |
| System | `events` (audit trail), `exports` (export jobs) |

Backend-only collections have no `match` block, so clients are denied by default — e.g.
`stripePayoutAlerts` (written by `https/stripe/events.ts` and `https/stripe/commissions.ts`).
A new collection needs a `match` block in `firestore.rules` (see `firestore-rules` skill), a
frontend model, and a backend model in `functions/src/models/`.

There is **no** `activities`, `memberships`, `settings`, `counters`, `reports`, or `imports`
collection. Change history goes to `events`.

### Models and `converter`

`functions/src/models/*.ts` declares one class per collection (`declare` fields, no runtime
logic). `Model` (`models/-model.ts`) has only `id?`; `BaseModel` (`models/base.ts`) adds
`createdAt`, `createdBy`, `modifiedAt`, `modifiedBy`. References are typed
`DocumentReference<XModel, XModel>`; timestamps `Timestamp | FieldValue`.

`converter(Model)` (`utils/converter.ts`) strips `id` on write and injects `{ ...new Model(), ...data, id: doc.id }` on read:

```typescript
import { getFirestore } from 'firebase-admin/firestore';
import ClientModel from '../../models/client.js';
import converter from '../../utils/converter.js';

const clients = getFirestore()
  .collection('clients')
  .withConverter(converter(ClientModel));

const doc = await clients.doc(id).get();
const client = doc.data(); // ClientModel | undefined, with `id`
```

A reference stored on a document can be re-typed the same way:
`purl.client.withConverter(converter(ClientModel))` (`https/purls/get.ts`).

### Writing documents — A3 shape

Server-created documents fill every field the model declares, including explicit `null`s
(the Admin SDK rejects `undefined` values). From `utils/notifications.ts`:

```typescript
getFirestore()
  .collection('notifications')
  .withConverter(converter(NotificationModel))
  .add({
    createdAt: FieldValue.serverTimestamp(),
    createdBy: userRef,
    modifiedAt: null,
    modifiedBy: null,
    user: userRef,
    isRead: false,
    title,
    body,
    bodyHTML,
    // …every other reference field explicitly null…
  });
```

Prefer the existing helpers over raw writes: `createNotification` /
`createMultipleNotifications` / `createMessage` (`utils/notifications.ts`), `createEvent`
pattern in the `firestore/*/update.ts` triggers (see `deep-object-diff` skill),
`claimSend` (`utils/claim-send.ts`), `writeBatch` (`utils/write-batch.ts`).

### Reads and queries

```typescript
// Single doc
const snap = await ref.get();          // snap.exists, snap.id, snap.data()

// Query by reference (relations are refs, not id strings)
const files = await getFirestore()
  .collection('messageFiles')
  .withConverter(converter(MessageFileModel))
  .where('message', '==', messageRef)
  .get();
files.docs.map((d) => d.data());       // files.empty, files.size

// Document id comparisons
users.where(FieldPath.documentId(), '!=', id)    // https/users/check-email.ts

// Ordering, limits, cursors
col.orderBy('createdAt', 'desc').limit(20).startAfter(lastSnap)

// OR / nested filters
col.where(Filter.or(Filter.where('status', '==', 'a'), Filter.where('status', '==', 'b')))

// Many docs in one round trip (A3 chunks the ids first; see utils/chunk.ts)
const snaps = await getFirestore().getAll(...refs);

// Count without reading docs (https/client-form-recipients/list.ts)
const total = (await query.count().get()).data().count;
```

Operators: `==`, `!=`, `<`, `<=`, `>`, `>=`, `array-contains`, `array-contains-any`, `in`,
`not-in`. `in`/`array-contains-any` take up to 30 values, `not-in` up to 10; `!=`/`not-in`
skip docs missing the field. `AggregateField.sum()` / `.average()` exist via
`query.aggregate({...})` but A3 currently only uses `count()`.

A3 has **no collection-group queries** (and no collection-group indexes). Don't add one
without also adding the index.

### Batches

```typescript
const batch = getFirestore().batch();
snapshot.docs.forEach((doc) => batch.delete(doc.ref));
await batch.commit();
```

For fan-out updates over a query result use `writeBatch(docs, data)` from
`utils/write-batch.ts`, which commits in chunks of 499. The cascade-delete triggers
(`firestore/enrollment-logs/delete.ts`, `firestore/enrollment-log-rows/delete.ts`) page with
`.limit(BATCH_SIZE)` and loop until the query is empty.

### Transactions

Reads first, then writes; the callback may run more than once, so keep it free of external
side effects (send email / call Stripe *after* the transaction resolves). The canonical A3
example is `utils/claim-send.ts`:

```typescript
export default function claimSend(ref: DocumentReference, sendable: string): Promise<boolean> {
  return getFirestore().runTransaction(async (transaction) => {
    const doc = await transaction.get(ref);
    if (doc.data()?.status !== sendable) {
      return false;
    }
    transaction.update(ref, { status: 'sending', claimedAt: FieldValue.serverTimestamp() });
    return true;
  });
}
```

Other real transactions: `https/clients/merge.ts`, `https/clients/unmerge.ts`,
`firestore/tma-referrals/write.ts`, `utils/client-form-recipients.ts`,
`utils/tma-group-membership.ts`, provisioning in `https/stripe/events.ts`.
`transaction.getAll(...refs)` reads several docs at once; `{ readOnly: true }` and
`{ maxAttempts }` are accepted as the second argument.

### FieldValue and Timestamp

- `FieldValue.serverTimestamp()` for `createdAt`/`modifiedAt`/`sentAt`/`claimedAt` on server
  writes. `FieldValue.delete()`, `increment()`, `arrayUnion()`, `arrayRemove()` exist; A3
  uses `delete()` once and the others not at all.
- `Timestamp.now()`, `Timestamp.fromDate(d)`, `Timestamp.fromMillis(ms)`; `ts.toDate()`,
  `ts.toMillis()`. Compare with `toMillis()`, not `>` on the objects.
- To hand a document to an external service (Algolia, diffs), use `serialize()` from
  `utils/serialize.ts`: `Timestamp` → `Date` / `string` / Unix seconds, `DocumentReference` →
  id (or the expanded doc with `expandRefs: true`).
- Display formatting: `utils/timestamp.ts` (`MM/DD/YYYY` via dayjs).

### Not used in A3 (available in v13)

`BulkWriter` (`db.bulkWriter()`), `recursiveDelete()`, `listCollections()` /
`listDocuments()`, `onSnapshot` listeners. Avoid `onSnapshot` inside functions — use a
trigger. (`select(...fields)` projections appear in `utils/license-status.ts`; `offset()` in
`https/client-form-recipients/list.ts` — it still bills for skipped docs, so prefer
`startAfter` cursors for new paging.)

### Composite indexes

- `firestore.indexes.json` (repo root) has ~500 composite indexes, all `queryScope:
  "COLLECTION"`, no `fieldOverrides`. The root `pnpm indexes` script regenerates it from the
  deployed project (`firebase firestore:indexes > firestore.indexes.json`).
- A query that needs a missing index fails with `FAILED_PRECONDITION` and a create-index link
  (Sentry's `maxValueLength: 500` in `functions/src/index.ts` exists so that link isn't
  truncated). Add the index to `firestore.indexes.json` in the same PR; it ships with the
  next release deploy (a human step — see `cloud-functions` skill).
- Index entry shape:
  ```json
  {
    "collectionGroup": "affiliations",
    "queryScope": "COLLECTION",
    "fields": [
      { "fieldPath": "referringAgent", "order": "ASCENDING" },
      { "fieldPath": "createdAt", "order": "DESCENDING" }
    ]
  }
  ```

### Backup and restore

`functions/src/pubsub/backup-firestore.ts` — daily 19:00 America/Los_Angeles,
`retryCount: 2`, all collections (`collectionIds: []`):

```typescript
import { v1 } from 'firebase-admin/firestore';
import { onSchedule } from 'firebase-functions/v2/scheduler';

const client = new v1.FirestoreAdminClient();
const BUCKET = 'gs://backup-taia-brokers-prod';
// …
const [response] = await client.exportDocuments({
  name: client.databasePath(projectId, '(default)'),
  outputUriPrefix: `${BUCKET}/cloud-firestore/${date}`, // YYYY-MM-DD in LA time
  collectionIds: [],
});
```

Restores (`importDocuments` / `gcloud firestore import`) are a manual, human operation
documented in `functions/FIRESTORE_BACKUP.md`.

### Limits worth remembering

- 1 MiB per document; ~1 sustained write/second per document.
- Keep batches at ≤ 500 writes (A3's helper uses 499).
- No full-text search — A3 mirrors 9 collections to Algolia (`algolia` skill).
