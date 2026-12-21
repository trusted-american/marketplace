## Cloud Storage in A3

One default bucket (`<project>.appspot.com`; `demo-project.appspot.com` on the emulator,
port 9199). No custom buckets except the backup bucket `gs://backup-taia-brokers-prod`,
which only the backup export writes to.

### Path convention

Objects live under the **Firestore collection name and document id** that owns them:

```
<collection>/<docId>/<filename>
e.g. clientFiles/<clientFileId>/policy.pdf
     enrollmentLogRowFiles/<id>/application.pdf
     exports/<exportId>/<name>.csv
```

- `storage.rules` has one `match /<collection>/{id}/{x=**}` block per prefix (~27:
  `agencies`, `agencyFiles`, `brands`, `carriers`, `carrierFiles`, `carrierLevels`,
  `clientFiles`, `groups`, `clientMailerOrders`, `enrollmentFiles`, `enrollmentIssueFiles`,
  `enrollmentLogs`, `enrollmentLogRowFiles`, `inquiries`, `learningModules`, `licenseFiles`,
  `marketingEvents`, `medicareKitOrders`, `messageFiles`, `quotes`, `resources`,
  `statementFiles`, `ticketFiles`, `users`, `userFiles`, `userSecrets`, `websiteOrders`).
  A new upload location needs a new block.
- The storage rules reuse the Firestore permission model through
  `firestore.get(/databases/(default)/documents/users/$(request.auth.uid)).data`
  (`isAuth()`, `authUser()`, `isAdmin()`, `hasPermission(key)`, `small()` = under 50 MB).
  Every block sets `allow list: if false` and `allow update: if false`.
- `firestore.rules` `isOwnStoragePath(value, collection, docId)` requires a path-backed
  file's stored value to be its own `<collection>/<docId>/…` path on create.

### Frontend uploads — `app/models/file.ts`

```typescript
export async function uploadFile<T extends Model>(
  record: T,
  attr: keyof T & string,
  path: string,
  options?: { storePath?: boolean },
): Promise<UploadResult | null>
```

- Builds `${buildCollectionName(record._modelName)}/${record.id}/${path}` and calls
  `uploadBytes`. Only uploads when the attribute holds a `File`.
- `storePath: true` stores the object path; otherwise it stores a `getDownloadURL()` result.
- `deleteFile(record, attr, removePreviousValue?)` deletes the object behind the attribute.
- `FileModel` (`@attr url`, `name`, `size`) is the base for file models; subclasses set
  `protected override storesPath = true` when they hold PHI — today `enrollment-file`,
  `enrollment-log`, `enrollment-log-row-file`.
- Some editors upload directly with `uploadBytesResumable` for progress
  (`app/components/editors/carrier.gts`, `app/components/editors/group.gts`).

### Path vs download URL (security)

A `getDownloadURL()` token bypasses `storage.rules`, never expires, and outlives the
Firestore doc. For anything with member PII, store the **path** and read it through
`app/utils/storage-file.ts` (`getBlob`, so the rules run on every read; `isStoragePath()`
tells legacy URLs from paths). Background and the pending data migration:
`docs/storage-token-migration.md`. New file models holding PII should set `storesPath = true`.

### Backend (Admin SDK)

```typescript
import { getStorage } from 'firebase-admin/storage';

const bucket = getStorage().bucket(); // default bucket
```

Real uses:

| File | Operation |
|---|---|
| `firestore/enrollment-logs/delete.ts`, `firestore/enrollment-log-rows/delete.ts` | `bucket.deleteFiles({ prefix: \`enrollmentLogRowFiles/${doc.id}/\` })` before deleting the Firestore docs ("bytes before docs" — the doc id is the only pointer to the prefix), with bounded concurrency |
| `utils/export.ts` (`uploadFile(id, file)`) | `bucket.upload(localPath, { destination: \`exports/${id}/${name}\` })`, then `makePublic()` and returns `metadata.mediaLink` |
| `utils/download.ts` | Not Storage SDK: `fetch`es URLs into `os.tmpdir()` (used for email attachments in `utils/send-email.ts`) |

`makePublic()` is the existing export behavior; don't copy it for anything containing PII.

Other `@google-cloud/storage` `File`/`Bucket` methods available through the Admin SDK
(not used in A3 today): `file.save(buffer, { contentType })`, `file.download()`,
`file.exists()`, `file.getMetadata()`, `file.delete({ ignoreNotFound: true })`,
`bucket.getFiles({ prefix })`, `file.getSignedUrl({ action: 'read', expires })`. A signed
URL is still a bearer credential — prefer rules-checked reads.

Functions run in a temp-dir sandbox: write scratch files under `os.tmpdir()` and remove
them afterwards (`utils/export.ts` `removeFile`).
