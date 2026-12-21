---
name: firestore-rules
description: A3 Firestore and Storage security rules — the real helper library at the top of firestore.rules (isAuth, isAdmin, hasPermission, isEnabled, isOwner, isAgencyPrincipal, hasKeys, changedKeys, baseCreate, baseUpdate, valid), the standard match-block shape for flat camelCase collections, storage.rules, mocha rules tests on the demo-rules emulator project, and the retired-collection procedure
version: 0.3.0
---

# Firestore Security Rules (A3)

## How to use this skill

This file is an **index** plus the facts you need for most rule changes. Read one
reference file only when the task needs it; never read the whole `reference/` directory.

| File | Covers |
|------|--------|
| `reference/01-rules-language.md` | Generic rules language: operations, `request`/`resource`, types, map/list/string functions, `get`/`exists`, limits |
| `reference/02-a3-helpers.md` | Every top-level helper in `firestore.rules`, verbatim, with what each one really checks |
| `reference/03-a3-match-patterns.md` | Real match blocks to copy: admin-only, permission-or-owner, child-of-parent, files, anonymous create, server-only; retiring a collection |
| `reference/04-testing.md` | Rules tests (`functions/src/tests/rules/*-test.ts`) and behavioural ability unit tests |
| `reference/05-storage-rules.md` | `storage.rules` helpers, path shape, and how it pairs with `FileModel` |
| `reference/06-anti-patterns-and-performance.md` | Mistakes that deny everything or open a hole, and the `get()` budget |

## The files

- `firestore.rules` at the A3 repo root (~145 KB, `rules_version = '2'`, ~90 top-level
  `match` blocks). Helpers are defined once at the top of
  `match /databases/{database}/documents`; each collection then gets one flat block.
- `storage.rules` (~15 KB) — its own, smaller helper set (`isAuth`, `authUser`, `isAdmin`,
  `hasPermission`, `small`).
- `firestore.indexes.json` — composite indexes.
- All three ship with the release deploy (a published GitHub release runs
  `firebase deploy --force`). That is a human step: never deploy rules yourself.

## How app writes reach the rules

Knowing what the adapter sends is what makes a rule pass or fail:

- Collections are **flat, top-level, camelCase plural** of the model name
  (`client-note` → `clientNotes`). There are no subcollections; a child record points at
  its parent with a reference field (`client`, `enrollment`, …).
- Every save is a `writeBatch` with `set(docRef, wholeRecord, { merge: true })` — the
  whole serialized record, not just changed fields. `request.resource.data` (aliased
  `body()`) is the full merged document, so create rules check the key set with
  `hasKeys(...)` and update rules check what changed with `changedKeys(...)`.
- `belongsTo` fields arrive as `DocumentReference`s → check with `is path`, and compare to
  the caller with `get(ref).id == request.auth.uid` (that is what `isOwner` does) or a
  path literal. They are never uid strings. `hasMany` fields are never written.
- `BaseModel` records carry `createdAt`, `createdBy`, `modifiedAt`, `modifiedBy`
  (`baseKeys()`). On create the `null-timestamp` transform sends `serverTimestamp()` for
  `createdAt` (so `createdAt == request.time`) and `modifiedAt: null`; on update it sends
  `serverTimestamp()` for `modifiedAt`, and the application serializer drops `createdAt`
  from the payload so the stored value survives the merge.

## Helpers (top of `firestore.rules`)

| Helper | Meaning |
|--------|---------|
| `isAuth()` | `request.auth != null` |
| `authUser()` | `get(users/$(request.auth.uid)).data` |
| `isAdmin()` | signed in and `authUser().permission.isAdmin` |
| `hasPermission(key)` | `isAdmin() && authUser().permission[key]` — flags only count for admins |
| `isEnabled()` | signed in and `authUser().isEnabled` |
| `isOwner(ownerKey, resource)` | `get(resource.data[ownerKey]).id == request.auth.uid` |
| `isAgencyPrincipal(agencyRef)` / `isAgencyAssociate(agencyRef)` | caller is `user`/`principal2..5` (and, for associate, `associate..associate3`) on the agency |
| `isGroupAssociate(groupRef)`, `isGroupMember(groupRef)`, `namesMe(res, key)` | group seats; `namesMe` is the null-safe path comparison |
| `body()` | `request.resource.data` |
| `hasKeys(keys)` | `body().keys().hasOnly(keys)` |
| `changedKeys(keys)` | `body().diff(resource.data).affectedKeys().hasOnly(keys)` |
| `unchanged(key)` | `body()[key] == resource.data[key]` |
| `baseKeys()` | `['createdAt', 'createdBy', 'modifiedAt', 'modifiedBy']` |
| `baseCreate()` / `baseCreateAnonymous()` / `baseUpdate()` | base-field shape on create (signed in / signed out) and update |
| `isOwnStoragePath(value, collection, docId)` | a file `url` is its own `<collection>/<docId>/…` object (create only) |

There is no `isSuper()`, `isAuthenticated()`, `getUserDoc()` or `onlyAllowedFields()` in
A3. Full source and caveats: `reference/02-a3-helpers.md`.

## The standard block

Copy the shape of `match /knowledgeHubCategories` (admin-managed, agents read live ones):

```
match /knowledgeHubCategories/{knowledgeHubCategory} {
  function valid() {
    return body().title is string
        && (body().subtitle is string || body().subtitle == null)
        && body().order is number
        && body().isArchived is bool;
  }
  allow create:
    if isAdmin()
    && hasKeys(baseKeys().concat(['title', 'subtitle', 'order', 'isArchived']))
    && baseCreate()
    && valid();
  allow read:
    if isAdmin()
    || (isEnabled() && resource.data.isArchived == false);
  allow update:
    if isAdmin()
    && changedKeys(baseKeys().concat(['title', 'subtitle', 'order', 'isArchived']))
    && baseUpdate()
    && valid();
  allow delete:
    if isAdmin();
}
```

Rules of thumb:

- The key list in `hasKeys`/`changedKeys` is **every attribute and belongsTo on the
  model** (minus `serialize: false` attrs). A new model attribute without a rules change
  fails every save.
- `valid()` is per-block, types every field, and allows `null` wherever the model can
  hold null. Enums use `in [...]`.
- Admin staff go through `hasPermission('canXxx')` (flag on `app/models/permission.ts`);
  agents go through ownership (`isOwner('user', resource)`, `isOwner('user',
  get(resource.data.client))`, agency/group helpers) and `isEnabled()`.
- Rules are not filters: a list query must be provably within the read rule. Agent
  queries therefore pin the owner (`where('user', '==', doc(db, 'users', uid))`) or the
  visibility flag (`where('isArchived', '==', false)` for the block above).
- Pin what a write must not move with `unchanged('field')`, and authorize child-record
  updates on `resource.data.<parent>`, never `body().<parent>` (see `match
  /enrollmentFiles`).
- Server-only collections are `allow read, write: if false;` (e.g. `purls`,
  `groupPurchases`) and are written by Cloud Functions with the Admin SDK.

More shapes (permission-or-owner, child-of-client, files, anonymous client-form create):
`reference/03-a3-match-patterns.md`.

## Keep the ability in step

Every block has a matching `app/abilities/<model>.ts` (see the `auth-permissions` skill).
`canCreate/canRead/canUpdate/canDelete` should grant what the rule grants: the ability
hides UI, the rule is the enforcement. Comments on both sides say "Mirrors the
`clientNotes` create rule" — keep that habit. When you add a `canXxx` flag, add it to
`app/models/permission.ts`, `functions/src/models/permission.ts`, and the permission
editor/pane components, or nobody can grant it.

## Tests (written, never run locally)

- Rules tests: mocha files in `functions/src/tests/rules/<collection>-test.ts` using
  `rulesEnv`/`seed`/`seedUser`/`as`/`anonymous`/`baseCreate`/`baseUpdate`/`uniq` from
  `./setup.js`; they load the real `firestore.rules` into the emulator under project
  `demo-rules`. **Register the file in `functions/src/tests/index.ts`** or it never runs.
  CI runs them in the "Test (Functions)" job (`pnpm test:functions`).
- Ability unit tests: `tests/unit/abilities/<model>-test.ts`.

Details and a skeleton: `reference/04-testing.md`.

## Retiring a collection or field

From `docs/legacy/README.md`: in the PR that removes a model, rules block, or fields, add
a `docs/legacy/<page>.md` (status, what it was, document shape taken from the model and
rules block before deletion, references, replacement, cleanup) and a row in the README
table. Removing a `match` block makes the collection deny-by-default; dropping its
indexes from `firestore.indexes.json` deletes them on the next release deploy. When you
remove fields from a retained model, keep them in the `hasKeys`/`changedKeys` allowlists
for one release (comment why), because tabs on the previous build still send them.

## Further reading

- Rules language: https://firebase.google.com/docs/firestore/security/rules-conditions
- Rules and queries: https://firebase.google.com/docs/firestore/security/rules-query
- Unit testing rules: https://firebase.google.com/docs/rules/unit-tests
