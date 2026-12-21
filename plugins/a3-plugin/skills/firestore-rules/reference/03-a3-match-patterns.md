## A3 Match-Block Patterns

Every block is a top-level, camelCase plural collection (`client-note` →
`clientNotes`). Pick the closest pattern, then open the real block in `firestore.rules`
(`grep -n "match /<collection>/" firestore.rules`) and copy from there — these excerpts
are trimmed.

### 1. Admin-managed, agents read

`match /knowledgeHubCategories` (full block in `../SKILL.md`), `match /learningModules`.
`isAdmin()` for writes; `isAdmin() || (isEnabled() && resource.data.isArchived == false)`
for reads, which forces agent list queries to pin `isArchived == false`.

### 2. Permission flag for staff, ownership for agents

`match /statements` (trimmed):

```
allow create:
  if hasPermission('canCreateStatement')
  && hasKeys(baseKeys().concat(['isArchived', 'user', 'agency', 'parent', 'type', 'status', /* … */]))
  && baseCreate()
  && valid();
allow read:
  if hasPermission('canReadStatement')
  || ((isOwner('user', resource)
    || isAgencyPrincipal(resource.data.agency)
  ) && resource.data.status == 'completed');
allow update:
  if hasPermission('canUpdateStatement')
  && changedKeys(baseKeys().concat([/* same list */]))
  && baseUpdate()
  && valid();
allow delete:
  if hasPermission('canDeleteStatement');
```

`valid()` there shows the nullable-reference idioms:
`(body().parent is path || body().parent == null)` and an exclusive pair
`((body().user is path && body().agency == null) || (body().user == null && body().agency is path))`.

### 3. Child record of a parent

`match /clientNotes` — the parent is a reference field, and ownership is checked through
it:

```
match /clientNotes/{clientNote} {
  function valid() {
    return body().content is string
        && body().client is path;
  }
  allow create:
    if (hasPermission('canReadClient') || isOwner('user', get(body().client)) || get(body().client).data.form is path)
    && hasKeys(baseKeys().concat(['content', 'client']))
    && (baseCreate() || (get(body().client).data.form is path && baseCreateAnonymous()))
    && valid();
  allow read:
    if hasPermission('canReadClient')
    || isOwner('user', get(resource.data.client))
    || isOwner('referredBy', get(resource.data.client))
    || isAgencyAssociate(get(get(resource.data.client).data.user).data.agency)
    || isGroupAssociate(get(resource.data.client).data.group);
  allow update:
    if (hasPermission('canReadClient') || isOwner('user', get(resource.data.client)) || isAgencyAssociate(get(get(resource.data.client).data.user).data.agency))
    && changedKeys(baseKeys().concat(['content', 'client']))
    && baseUpdate()
    && valid();
  allow delete:
    if hasPermission('canReadClient')
    || isOwner('user', get(resource.data.client));
}
```

- Create uses `body().client`; read/update/delete use `resource.data.client`.
- The `client.notes` hasMany loads as a query `where('client', '==', clientRef)`, so the
  read rule is evaluated for that one client — no index of owners is needed.
- The anonymous branch exists because the public client form writes child records
  signed-out; most new collections do not need it.

### 4. Path-backed file record

`match /enrollmentFiles` (trimmed) — pairs with `storage.rules` and `FileModel` with
`storesPath = true`:

```
allow create:
  if (hasPermission('canReadEnrollment') || isOwner('user', get(body().enrollment)))
  && hasKeys(baseKeys().concat(['url', 'name', 'size', 'enrollment', 'isOriginal', 'isFinal', 'isPrivate', 'keywords']))
  && baseCreate()
  && valid()
  && isOwnStoragePath(body().url, 'enrollmentFiles', enrollmentFile)
  && body().size is number;
allow update:
  if (hasPermission('canReadEnrollment') || isOwner('user', get(resource.data.enrollment)))
  && changedKeys(baseKeys().concat([/* same list */]))
  && baseUpdate()
  && valid()
  && unchanged('url')
  && unchanged('size')
  && unchanged('enrollment');
allow delete:
  if hasPermission('canDeleteEnrollmentFile');
```

The comment above its `update` rule is the reason for the pins: authorize on
`resource.data.enrollment`, and pin `enrollment`, or a caller could re-point someone
else's file at their own record and read the object through `storage.rules`.

Every `FileModel` subclass serializes `url`, `name`, `size` plus its own fields, so the
key list always includes those three.

### 5. Model without base fields

Models that extend `./-model` instead of `BaseModel` (e.g. `carrier-product`) send no
`createdAt`/`createdBy`/…, so their block omits `baseKeys()`/`baseCreate()`/`baseUpdate()`:

```
match /carrierProducts/{carrierProduct} {
  function valid() {
    return body().carrier is path
        && body().product is path;
  }
  allow create: if isAdmin() && hasKeys(['carrier', 'product']) && valid();
  allow read:   if isAdmin() || isEnabled();
  allow update: if isAdmin() && changedKeys(['carrier', 'product']) && valid();
  allow delete: if false;
}
```

### 6. Server-only

```
// pURL tokens: server-only, Admin SDK only
match /purls/{purl} {
  allow read, write:
    if false;
}
```

Cloud Functions use the Admin SDK, which bypasses rules. Use this for tokens, locks,
counters and anything a client must never read. `allow delete: if false;` on its own is
also common: records that are archived (`isArchived`) rather than deleted.

### 7. Guarding sensitive fields on update

`match /users` shows the style: each sensitive field gets an `xUnchanged()` check that
only a permission can bypass, e.g. `(enabledUnchanged() || hasPermission('canCreateUser'))`,
and a self-update branch that pins `type`, `status`, and keeps
`permission.isAdmin`/`isSuper` false. Never let a non-admin write `permission`.

### Checklist for a new block

1. Collection name = camelCase plural of the model name.
2. `valid()` types every serialized field (nullable where the model allows null).
3. Create: who + `hasKeys(baseKeys().concat([...every field]))` + `baseCreate()` + `valid()`.
4. Read: staff flag `||` ownership chain; make sure every query the app runs is
   provable (owner-scoped or flag-pinned).
5. Update: who + `changedKeys(...)` + `baseUpdate()` + `valid()` + `unchanged(...)` pins.
6. Delete: narrowest that works; `if false` if records are archived instead.
7. Matching ability in `app/abilities/<model>.ts`, a rules test, and (for files) a
   `storage.rules` block.

### Retiring a collection or fields

Follow `docs/legacy/README.md`:

- Same PR: add `docs/legacy/<topic>.md` with the sections Status, What it was, Document
  shape (from the model and the rules block before you delete them), References from
  other collections, Replacement, Cleanup notes; add a row to the README table.
- Removing the `match` block makes the collection deny-by-default for clients; the data
  stays and the Admin SDK can still read it. No deletion is run over Firestore.
- Removing its composite indexes from `firestore.indexes.json` deletes them at the next
  release deploy (`--force`).
- Removing fields from a model that stays: drop them from the model, keep them in the
  `hasKeys`/`changedKeys` allowlists **for one release** with a comment (a tab on the
  previous build still sends them on every save), and constrain them (e.g. only `null`)
  while allowed. See `docs/legacy/organization-memberships-and-teams.md` and the
  `questions` comment in `match /clientForms`.
