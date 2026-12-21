## Storage Rules (`storage.rules`)

### How uploads are laid out

`uploadFile(record, attr, name, { storePath? })` in `app/models/file.ts` writes the
object to:

```
<collectionName>/<record.id>/<name>
```

where `collectionName` is the same camelCase plural the Firestore document uses
(`clientFiles/clie_…/policy.pdf`, `carriers/carr_…/logo`). `FileModel.save()` uploads
`url` before the document is written; `destroyRecord()` deletes the object first. Other
models call `uploadFile` directly for image/file attributes (`brand.logoURL`,
`carrier.logoURL`, `learningModule.previewURL`, …).

With `storePath: true` (a `FileModel` subclass setting `storesPath = true`: currently
`enrollment-file`, `enrollment-log`, `enrollment-log-row-file`) the attribute holds the
object **path** and every read goes through `storage.rules` via `a3/utils/storage-file`.
Without it the attribute holds a `getDownloadURL()` URL, a non-expiring token that
bypasses the rules. Prefer paths for anything holding PHI/PII; see
`docs/storage-token-migration.md`.

### Helpers

`storage.rules` has its own small set (Storage reads Firestore with `firestore.get` and
the `(default)` database):

```
function isAuth() {
  return request.auth != null;
}

function authUser() {
  return firestore.get(/databases/(default)/documents/users/$(request.auth.uid)).data;
}

function isAdmin() {
  return isAuth()
      && authUser().permission.isAdmin;
}

function hasPermission(permissionKey) {
  return isAdmin()
      && authUser().permission[permissionKey];
}

function small() {
  return request.resource.size < 50 * 1024 * 1024; // 50MB
}
```

Ownership checks are written per block (there is no shared `isOwner` here).

### Block shape

One block per collection prefix, `get`/`list` split, `list` and `update` always false:

```
match /carrierFiles/{carrierFile}/{x=**} {
  allow create: if isAdmin();
  allow get: if isAdmin();
  allow list: if false;
  allow update: if false;
  allow delete: if isAdmin();
}
```

Ownership through the Firestore document (`match /clientFiles`):

```
match /clientFiles/{clientFile}/{x=**} {
  function ownsClientFile() {
    return isAuth()
        && firestore.get(
             firestore.get(/databases/(default)/documents/clientFiles/$(clientFile)).data.client
           ).data.user == /databases/(default)/documents/users/$(request.auth.uid);
  }
  allow create: if isAuth();
  // Uploads call getDownloadURL before the Firestore doc is written; allow that
  // brief creation window, then require ownership (non-private) once it exists.
  allow get: if isAdmin()
    || (isAuth() && !firestore.exists(/databases/(default)/documents/clientFiles/$(clientFile)))
    || (ownsClientFile()
        && firestore.get(/databases/(default)/documents/clientFiles/$(clientFile)).data.isPrivate == false);
  allow list: if false;
  allow update: if false;
  allow delete: if isAdmin() || ownsClientFile();
}
```

Path-backed files need no "creation window": `match /enrollmentFiles` grants `get` with
`hasPermission('canReadEnrollment') || ownsEnrollmentFile()` only, and its comments say
the rule must stay in step with the `enrollmentFiles` read rule in `firestore.rules`.
User-chosen uploads add `small()` (and a content-type check where it matters, e.g.
`request.resource.contentType.matches('image/.*')` on `learningModules`).

### When you add a file-bearing model

1. Pick the Firestore collection name (camelCase plural of the model name).
2. Add `match /<collection>/{id}/{x=**}` to `storage.rules` mirroring the Firestore read
   rule for `get`, with `list: if false` and `update: if false`.
3. If the record holds member PII, set `storesPath = true` on the model and add
   `isOwnStoragePath(body().url, '<collection>', <id>)` + `unchanged('url')` to the
   Firestore block (see `03-a3-match-patterns.md`, pattern 4).
4. A3 has no automated `storage.rules` tests, so review the block against the Firestore
   read rule by hand.
