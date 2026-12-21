---
name: algolia
description: Algolia search in A3 — backend sync via utils/search.ts updateIndex/updateIndexPartial from updateSearchCache Firestore triggers (algoliasearch 5, ALGOLIA_PREFIX-prefixed indices for agencies, carriers, clients, enrollmentFiles, enrollments, groups, statementFiles, statements, users), per-user secured keys from the algoliaApiKeys function, and the frontend search service (@algolia/client-search searchClient, find/findMultiple, key:value filters)
version: 0.2.0
---

# Algolia in A3

| Side | Package | Files |
|------|---------|-------|
| Backend | `algoliasearch` ^5 (`functions/package.json`) | `functions/src/utils/search.ts`, `functions/src/https/algolia/api-keys.ts`, nine `updateSearchCache` triggers |
| Frontend | `@algolia/client-search` ^5 (root `package.json`) | `app/services/search.ts` (service `search`), `app/models/algolia/api-key.ts` |
| Settings | — | repo-root `algolia/<index>.json` (`settings`, `rules`, `synonyms`) |

## Indices

Index name = `ALGOLIA_PREFIX` + camelCase plural collection. The backend reads the prefix from
`functions/.env.default` / `.env.local` (tests force `dev_`); the frontend uses
`config.algolia.prefix` (`prod_` in production, `dev_` otherwise, `config/environment.js`).

| Index | Synced by |
|-------|-----------|
| `agencies`, `carriers`, `clients`, `groups`, `statements`, `users` | `firestore/<dir>/write.ts` → `updateSearchCache` → `updateIndex('<index>', data)` |
| `enrollments` | `firestore/enrollments/write.ts` with `omitKeys` (drops `enrollmentLogRow`, `createdBy`, `modifiedBy`, `loggedBy`, … so `expandRefs` can't embed PII) |
| `enrollmentFiles`, `statementFiles` | `firestore/{enrollment-files,statement-files}/write.ts`; `statement-files` also pushes a `files` array onto the parent statement with `updateIndexPartial('statements', doc, { files })` |

The `algolia/*.json` files are a snapshot of each index's settings. Nothing in the repo applies
them — the live configuration is on the Algolia dashboard and can differ (for example
`app/routes/tma/search.ts` filters on `product.id`, which `algolia/enrollments.json` doesn't
list in `attributesForFaceting`). A filter on an attribute that isn't declared for faceting
silently matches nothing; call out any new facet in the PR so a maintainer adds it.

## Backend sync — `utils/search.ts`

```ts
import { updateIndex } from '../../utils/search.js';

export const updateSearchCache = onDocumentWritten('clients/{client}', ({ data }) =>
  updateIndex('clients', data),
);
```

`updateIndex(indexName, change, { omitKeys? })`:
- builds `algoliasearch(process.env.ALGOLIA_APPID!, process.env.ALGOLIA_APIKEY!)` per call;
- **deletes** the record (`deleteObject`) when the doc was deleted **or** has `isArchived === true`;
- otherwise drops `omitKeys`, runs `serialize(data, { dateFormat: 'number', expandRefs: true })`
  (Timestamps → Unix seconds, each reference → the referenced doc embedded one level with its
  `id`), and `saveObject({ indexName, body: { ...serialized, objectID: doc.id } })`.

`updateIndexPartial(indexName, doc, partialData)` → `partialUpdateObject`. To index a new
collection: add the `updateSearchCache` export in its `write.ts`, list PII/large refs in
`omitKeys`, add the index to the frontend `Searchable` union and `FindMultipleResponse`, and
note the new index/settings in the PR (indices are created on first write).

## Secured search keys — `algoliaApiKeys`

`functions/src/https/algolia/api-keys.ts` is a `createHttpApp()` app (`minInstances: 1`),
`GET /:id`, returning JSON:API `{ data: { type: 'algolia/api-key', id: '1', attributes: { key } } }`:

```ts
let restrictions: SecuredApiKeyRestrictions;
if (authUser.permission.isAdmin) {
  restrictions = { restrictIndices: ['*'] };
} else {
  restrictions = { filters: `user.id:${authUser.id}` };
}
const key = client.generateSecuredApiKey({ parentApiKey: process.env.ALGOLIA_SEARCHKEY!, restrictions });
```

So non-admins only ever see records whose embedded `user.id` is theirs — a record without a
`user` reference is invisible to agents. Env names: `ALGOLIA_APPID`, `ALGOLIA_APIKEY` (admin key,
backend only), `ALGOLIA_SEARCHKEY` (parent for secured keys), `ALGOLIA_PREFIX`.

## Frontend — `app/services/search.ts`

- `load()` fetches a key for the signed-in user (plain `fetch` to `algoliaApiKeys/1` with the
  user's ID token — deliberately not through the store, whose URL cache would leak an admin key
  across impersonation) and builds `searchClient(config.algolia.id, key)`.
- `reset()` drops the cached client; call it whenever the signed-in user changes.
- `find<T>(modelName, query, params?)` → `{ data: hits, total, pages }` on one index;
  `findMultiple(modelNames, query, params?)` → `{ user?: …, client?: …, … }` keyed by model name.
  Both `clearCache()` first and discard results if the user changed mid-flight.
- Query strings may contain `key:value` / `key:"value with spaces"` pairs, which are pulled out
  into `filters` and ANDed with `params.filters`.
- Hits are plain objects with belongsTo relations embedded (`FindResponseHit<T>`), not store
  records.

```ts
@service declare search: Search;

const response = await this.search.find<EnrollmentModel>('enrollment', query, {
  filters: `product.id:${config.membershipProductID}`,
});
```

Callers: `app/routes/{authenticated,admin,tma}/search.ts`, `app/routes/tma/contacts/search.ts`,
`app/components/{global-search-input,search-wrapper,form/power-select-async}.gts`. Non-admin TMA
routes also add `user.id:<uid>` to `filters` themselves (defense in depth on top of the secured key).

## Testing

Backend tests run with `ALGOLIA_PREFIX = 'dev_'` (`functions/src/tests/index.ts`). There is no
Algolia stub; trigger tests that would sync usually exercise other exports of the same file.

Docs: https://www.algolia.com/doc/libraries/javascript/v5/
