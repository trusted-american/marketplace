## A3 Helper Library (top of `firestore.rules`)

These are defined once inside `match /databases/{database}/documents` and used by every
block. Copied from `firestore.rules` (A3 master); re-check the top of the file before
relying on an exact body, and never invent new global helpers when one of these fits.
Collection-specific helpers (`valid()`, `isTmaReferral()`, `billingUnchanged()`, …) are
nested inside their own `match` block.

### Identity and permission

```
function isAuth() {
  return request.auth != null;
}

function authUser() {
  return get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
}

function isAdmin() {
  return isAuth()
      && authUser().permission.isAdmin;
}

function hasPermission(permissionKey) {
  return isAdmin()
      && authUser().permission[permissionKey];
}

function isEnabled() {
  return isAuth()
      && authUser().isEnabled;
}
```

- `permission` is the map stored on `users/{uid}` (the `PermissionModel` attributes:
  `isAdmin`, `isSuper`, `isVIP` and the `canCreateX`/`canReadX`/… flags in
  `app/models/permission.ts`). `hasPermission('canReadClient')` is only true for admins
  — the same rule as `_Ability.hasPermission` on the frontend.
- There is no `isSuper()` rules helper. `isSuper` exists on the frontend ability only.
- `isEnabled()` is the agent gate (an enabled, signed-in user). The frontend's
  `user.hasFullAccess` additionally requires not suspended and not banned.

### Ownership

```
function isOwner(ownerKey, resource) {
  return isAuth()
      && get(resource.data[ownerKey]).id == request.auth.uid;
}

function isAgencyPrincipal(agencyRef) {
  return isOwner('user', get(agencyRef))
      || isOwner('principal2', get(agencyRef))
      || isOwner('principal3', get(agencyRef))
      || isOwner('principal4', get(agencyRef))
      || isOwner('principal5', get(agencyRef));
}

function isAgencyAssociate(agencyRef) {
  return isAgencyPrincipal(agencyRef)
      || isOwner('associate', get(agencyRef))
      || isOwner('associate2', get(agencyRef))
      || isOwner('associate3', get(agencyRef));
}

function isGroupAssociate(groupRef) {
  return isOwner('user', get(groupRef))
      || isOwner('user1', get(groupRef))
      || isOwner('user2', get(groupRef))
      || isOwner('user3', get(groupRef))
      || isOwner('company', get(groupRef))
      || isOwner('company1', get(groupRef));
}

function namesMe(res, ownerKey) {
  return isAuth()
      && res.data.get(ownerKey, null) == /databases/$(database)/documents/users/$(request.auth.uid);
}

function isGroupMember(groupRef) {
  return namesMe(get(groupRef), 'user')
      || namesMe(get(groupRef), 'user1')
      // … same six fields as isGroupAssociate
      || namesMe(get(groupRef), 'company1');
}
```

- `isOwner` takes a key and a *resource-like* value: `resource`, `request.resource`, or
  `get(<ref>)`. Typical calls: `isOwner('user', resource)`, `isOwner('user',
  request.resource)` on create, `isOwner('user', get(resource.data.client))` for a
  child of a client.
- `isOwner` resolves the reference with `get()` and errors on a null one, denying the
  whole rule. Where a field can be null or absent, use `namesMe` (path comparison,
  null-safe, no extra read).

### Request body and change control

```
function body() {
  return request.resource.data;
}

function hasKeys(keys) {
  return body().keys().hasOnly(keys);
}

function changedKeys(keys) {
  return body().diff(resource.data).affectedKeys().hasOnly(keys);
}

function unchanged(key) {
  return body()[key] == resource.data[key];
}
```

- `hasKeys` is for create (the full key set); `changedKeys` is for update (what moved).
  Because the adapter writes the whole record with `merge: true`, `hasKeys` on an update
  would also see every legacy key already stored — use `changedKeys`.

### Base fields

```
function baseKeys() {
  return ['createdAt', 'createdBy', 'modifiedAt', 'modifiedBy'];
}

function baseCreateAnonymous() {
  return body().createdAt == request.time
      && body().createdBy == null
      && body().modifiedAt == null
      && body().modifiedBy == null;
}

function baseCreate() {
  return body().createdAt == request.time
      && body().createdBy is path
      && body().modifiedAt == null
      && body().modifiedBy == null;
}

function baseUpdate() {
  return unchanged('createdAt')
      && unchanged('createdBy')
      && body().modifiedAt == request.time
      && body().modifiedBy is path;
}
```

- These match what `BaseModel.save()` + the `null-timestamp` transform send (see the
  `ember-data-warp-drive` skill). A model that does not extend `BaseModel` has no base
  fields: drop `baseKeys()`/`baseCreate()`/`baseUpdate()` from its block.
- `baseCreate()` only checks that `createdBy` is a path, not that it is the caller. Pair
  it with `isAuth()` (or an ownership check) so a signed-out caller cannot name a user —
  the `clients` create rule spells this out in a comment.
- `baseCreateAnonymous()` is for the signed-out client-form flows (`clients` and its
  child collections when `get(body().client).data.form is path`).

### Files

```
function isOwnStoragePath(value, collection, docId) {
  return value is string
      && docId.matches('^[A-Za-z0-9_-]+$')
      && (value == '' || value.matches('^' + collection + '/' + docId + '/.+$'));
}
```

- Used on **create** for path-backed file models (`FileModel` subclasses with
  `storesPath = true`, e.g. `enrollmentFiles`), with `unchanged('url')` on update.
  The `docId` pin stops a crafted ID from turning the regex into a wildcard.

### Domain helpers

`offerableMembershipTypes()` lists the membership plan keys a client form may offer; it
is used by the `clientForms` block. Look for similar domain lists at the top of the file
before hard-coding an enum in a new block.
