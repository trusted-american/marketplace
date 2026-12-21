## Anti-Patterns and Performance

### Mistakes that deny every write

| Mistake | Why it fails in A3 |
|---------|-------------------|
| `body().createdBy == request.auth.uid` | `createdBy` is a `DocumentReference` (path), never a uid string. Use `baseCreate()` (shape) plus an ownership check, or compare to `/databases/$(database)/documents/users/$(request.auth.uid)`. |
| `hasKeys([...])` missing a model attribute | The adapter writes the whole record; one unlisted key fails `hasOnly`. |
| `hasKeys` on update | The merged body contains every stored key, including legacy ones. Use `changedKeys`. |
| `body().optionalField` when the key may be absent | Absent key raises; use `body().get('optionalField', null)`. |
| `isOwner('x', ...)` where `x` can be null | `get(null)` errors and denies the whole rule. Use `namesMe(res, 'x')`. |
| `createdAt is timestamp` on create | The value must equal `request.time` (`serverTimestamp()`); `baseCreate()` already checks it. |
| Omitting `baseKeys()` for a `BaseModel` collection | The four base fields are always sent. |
| Including `baseKeys()` for a non-`BaseModel` collection | They are never sent; `baseCreate()` fails. |
| A nested `match /clients/{id}/notes/{note}` | A3 has no subcollections; `client-note` lives at `/clientNotes`. |
| A kebab-case path (`/client-notes`) | Collection names are camelCase plural. |

### Mistakes that open a hole

- **Authorizing a child on `body().<parent>` for update/delete.** Authorize on
  `resource.data.<parent>` and pin it with `unchanged('<parent>')` (see `enrollmentFiles`).
- **`baseCreate()` without `isAuth()`/ownership.** It only checks `createdBy is path`, so
  a signed-out caller could name any user.
- **Letting a user write their own `permission`, `isEnabled`, `status`, `type`.** In the
  `users` block, changing `isEnabled` (and the suspended/banned/archived flags) needs
  `hasPermission('canCreateUser')`, and a non-admin self-update must keep `type` and
  `status` unchanged and `permission.isAdmin`/`isSuper` false.
- **`hasPermission` assumed to work for agents.** It is admin-only by design; an agent
  path needs an explicit ownership/`isEnabled()` branch.
- **Bare `isAdmin()` where a flag exists.** `storage.rules` comments call this out:
  `isAdmin()` admits staff whose `canReadEnrollment` is off. Use `hasPermission(...)`.
- **A storage `get` broader than the Firestore read rule.** Keep the two in step.
- **Trusting a user-chosen ID inside a regex.** `isOwnStoragePath` pins `docId` to
  `[A-Za-z0-9_-]+` before interpolating it.
- **Frontend-only checks.** An ability that hides a button is not enforcement; the rule
  must refuse the write too.

### Performance and limits

- Each request may make a limited number of document-access calls (`get`/`exists`): 10
  for a single-document request or query, 20 for a batched write or transaction.
  `isAdmin()`, `hasPermission()` and `isEnabled()` all read the caller's own user
  document through `authUser()`.
- Ownership chains add reads: `isAgencyAssociate(get(get(resource.data.client).data.user).data.agency)`
  walks client → user → agency. Put the cheap staff check first
  (`hasPermission(...) || <ownership chain>`), and resolve a reference once and pass it
  down (the `enrollmentFiles` storage block does this after hitting the cap).
- Compare stored paths (`namesMe`, `== /databases/.../users/$(uid)`) instead of
  `get(ref).id` when you only need identity: no extra read, and null-safe.
- Queries: rules are checked against the query's constraints, not per document, so a
  well-scoped query is cheap to authorize. Unscoped agent queries are refused outright.
