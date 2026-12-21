## Rules Language — What A3 Uses

Generic Firestore rules syntax, trimmed to what matters when editing `firestore.rules`.
For A3's helpers see `02-a3-helpers.md`.

### Operations

```
allow read;    // = get + list
allow get;     // one document by path (findRecord, a belongsTo load)
allow list;    // a query (store.request(query(...)), a hasMany load, findAll)
allow write;   // = create + update + delete
allow create;  // document does not exist yet: resource == null
allow update;  // document exists: resource.data is the stored doc,
               // request.resource.data is the doc AFTER the write (merged)
allow delete;  // request.resource == null
```

A3 blocks normally spell out `create`, `read`, `update`, `delete` separately. Storage
rules split `get` and `list` (and set `list: if false`).

### `request`

```
request.auth            // null when signed out
request.auth.uid        // Firebase Auth uid == the users/{uid} document id in A3
request.auth.token      // ID-token claims (email, email_verified, firebase.sign_in_provider, ...)
request.resource.data   // incoming document; A3 aliases it as body()
request.time            // server time; serverTimestamp() fields equal it
request.method          // 'get' | 'list' | 'create' | 'update' | 'delete'
request.query.limit     // list only; also .offset and .orderBy
```

A3 does not use custom claims for permissions — permissions live on the user document
(`users/{uid}.permission`), read through `authUser()`.

### `resource`

```
resource.data           // stored document (null on create)
resource.id             // document id (same as the match wildcard)
resource.__name__       // full path
```

### Types

```
x is string | int | float | number | bool | list | map | path | timestamp | latlng | bytes
```

A3 uses `is path` for every reference field (belongsTo), `is timestamp` for dates,
`is number` for numbers (the SDK may send int or float), and `x is T || x == null` for
nullable fields.

### Maps, lists, sets, strings

```
body().keys().hasOnly([...])               // no keys outside the list
body().keys().hasAll([...])                // all listed keys present
body().diff(resource.data).affectedKeys()  // set of added/removed/changed keys
body().get('field', null)                  // read a key that may be absent (no error)
'k' in body()                              // key membership
['a', 'b'].concat(['c'])                   // A3 builds key lists this way
x in ['draft', 'completed']                // enum check
list.size(), list.hasAny([...])
s.matches('^[A-Za-z0-9_-]+$'), s.size(), s.lower(), s.split('/')
```

Reading an absent key with `body().field` raises an error and denies the request; use
`.get('field', default)` when the key is optional.

### Cross-document reads

```
get(/databases/$(database)/documents/users/$(request.auth.uid)).data
exists(/databases/$(database)/documents/clients/$(id))
get(resource.data.client)          // a stored reference can be passed directly
getAfter(...) / existsAfter(...)   // state after the batch commits
```

`get()` on a missing document returns null and `.data` on null raises, so guard with
`exists()` or compare stored paths instead (`namesMe` in `02-a3-helpers.md`). A3's own
comments warn that rules `&&` does not reliably absorb such errors: the request is
denied rather than the branch evaluating to false.

Limits: Firestore caps document-access calls (`get`, `exists`, `getAfter`, `existsAfter`)
per request — 10 for single-document requests and queries, 20 for batched writes and
transactions. A3's `storage.rules` comments count "distinct documents", and note that
re-resolving a chain per use once blew this cap.

### Paths

```
/databases/$(database)/documents/users/$(request.auth.uid)   // path literal with interpolation
body().createdBy is path                                       // stored reference
res.data.get('user', null) == /databases/$(database)/documents/users/$(request.auth.uid)
```

Storage rules use `/databases/(default)/documents/...` with `firestore.get(...)` /
`firestore.exists(...)`.

### Functions

```
function valid() {        // functions can be nested inside a match block
  return body().title is string;
}
```

Functions take arguments, can call each other, and have no loops. A3 defines shared
helpers once at the top of `match /databases/{database}/documents` and one `valid()` per
collection block.

### Queries and rules

Rules are not filters. For `list`, Firestore checks whether the rule holds for every
document the query could return, using the query's own constraints. A read rule of
`isAdmin() || (isEnabled() && resource.data.isArchived == false)` refuses an agent's
unfiltered query and accepts one with `where('isArchived', '==', false)`. A rule that
reads `get(resource.data.client)` works for a query constrained to one `client` value.
