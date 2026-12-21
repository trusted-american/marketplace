## Adapters, serializers, transforms

The store looks up `adapter:<model-name>` / `serializer:<model-name>` and otherwise falls
back to `application` — there is **no** fallback to a parent path, which is why the
`stripe/*`, `mailgun/*`, `pandadoc/*` and `ritter/*` models that load over the network each
have their own (often empty) adapter and serializer file (`stripe/checkout/line-item` is
embedded and has none). Every Firestore model uses `application`; only the non-Firestore
families and a few `attrs` overrides have their own files.

### Adapters

```
ember-cloud-firestore-adapter/adapters/cloud-firestore-modular  CloudFirestoreAdapter
  └── app/adapters/application.ts      ApplicationAdapter   (all Firestore models)

@warp-drive/legacy/adapter/rest  RESTAdapter
  ├── app/adapters/firebase.ts         FirebaseAdapter      (Cloud Functions HTTP)
  │     ├── app/adapters/stripe.ts     StripeAdapter → app/adapters/stripe/*.ts
  │     ├── app/adapters/mailgun.ts    MailgunAdapter → mailgun/domain.ts, mailgun/message.ts
  │     └── app/adapters/pandadoc.ts   PandadocAdapter → pandadoc/document.ts, form.ts, template.ts
  ├── app/adapters/ritter.ts           RitterAdapter (quote engine, called directly)
  └── app/adapters/contact-center-compliance/scrub.ts (DNC scrub, called directly)
```

#### `ApplicationAdapter` (`app/adapters/application.ts`)

- `generateIdForRecord` → `` `${type.substring(0, 4)}_${firestoreAutoId}` ``; returns `null`
  for types containing `/`.
- `query()` override: builds the query (`queryOption.filter?.(colRef) || colRef`, or
  `buildReference`), and when the query has a `limit` fetches `limit + 1` documents
  (`limitToLast` for `endBefore` paging) to set `meta.hasMore`, then trims the extra one.
  `meta.params` is a `structuredClone` of the query's Firestore filters.
- `findHasMany()` override: same `{ docs, meta }` payload shape for relationships.
- Realtime only when `isRealtime` is set on the query / relationship options.

#### `FirebaseAdapter` (`app/adapters/firebase.ts`)

```ts
export default class FirebaseAdapter extends RESTAdapter {
  @service declare session: Session;

  override host =
    config.environment === 'production'
      ? `https://${REGION}-${firebaseConfig.projectId}.cloudfunctions.net`
      : `http://${functions.emulator.hostname}:${functions.emulator.port.toString()}/${firebaseConfig.projectId}/${REGION}`;

  override headers = { Authorization: '' };

  override pathForType(modelName: string): string {
    modelName = modelName.replaceAll('/', '-');
    return super.pathForType(modelName); // 'stripe/customer' → 'stripeCustomers'
  }

  override async ajax(url: string, type: HTTPMethod, options?: unknown) {
    if (this.session.isAuthenticated) {
      const token = await this.session.getToken();
      this.headers['Authorization'] = `Bearer ${token}`;
    }
    return super.ajax(url, type, options);
  }

  // handleResponse(): a 401 calls `this.session.invalidate()`
}
```

The token is fetched per request in `ajax()`, not in a `headers` getter. The URL path is the
camelCase plural of the type, which matches the Functions export name
(`stripeCustomers`, `pandadocDocuments`).

#### `StripeAdapter` (`app/adapters/stripe.ts`)

Extends `FirebaseAdapter`; `buildQuery` copies `snapshot.adapterOptions.userId` onto the
query so admin screens can act for another agent. Per-model adapters in `app/adapters/stripe/`
are mostly empty subclasses; a few point at another function's route
(`app/adapters/stripe/commission-export.ts`):

```ts
/** Served by the commissions function rather than one of its own. */
export default class StripeCommissionExportAdapter extends StripeAdapter {
  override pathForType(): string {
    return 'stripeCommissions/export';
  }
}
```

`MailgunAdapter` and `PandadocAdapter` are empty `FirebaseAdapter` subclasses;
`PandadocDocumentAdapter` adds a `download()` method.

#### Direct third-party REST

`RitterAdapter` (`host = 'https://quoteengineapi.ritterim.com'`, strips `ritter/` in
`pathForType`) and `ContactCenterComplianceScrubAdapter` (key header from
`config.contactCenterCompliance`) extend `RESTAdapter` directly — no Functions hop, no
Firebase token.

### Serializers

| Serializer | Extends | Notes |
|---|---|---|
| `app/serializers/application.ts` | `CloudFirestoreSerializer` (`ember-cloud-firestore-adapter/serializers/cloud-firestore-modular`) | Copies the adapter's `meta` onto query and hasMany responses; `serializeAttribute` skips `createdAt` unless the record is new |
| `enrollment.ts`, `enrollment-log-row.ts`, `license.ts`, `ticket.ts`, `user.ts` | `ApplicationSerializer` | Only `override attrs = { field: { serialize: false } }` for denormalized/trigger-written fields |
| `firebase.ts` | `JSONAPISerializer` (`@warp-drive/legacy/serializer/json-api`) | Attribute keys unchanged; builds `links` for relationships from `pathForType` |
| `mailgun.ts` / `pandadoc.ts` | `FirebaseSerializer` | Mailgun dasherizes keys |
| `stripe.ts` (+ `stripe/*`) | `JSONSerializer.extend(EmbeddedRecordsMixin)` (`@warp-drive/legacy/serializer/json`, `…/rest`) | `underscore` keys, unwraps `data` arrays, `has_more` → `meta.hasMore`, relationship links |
| `ritter.ts` (+ `ritter/*`) | `JSONSerializer` | Re-keys `links`, unwraps `results` with index ids |
| `contact-center-compliance/scrub.ts` | `JSONSerializer` | `primaryKey = 'Phone'` |

Trigger-written fields must not be sent back (`app/serializers/enrollment-log-row.ts`):

```ts
/**
 * `hasFile` is written only by the `enrollmentLogRowFiles/{id}` trigger and is
 * not in the `firestore.rules` allowlists, so sending it would clobber the
 * trigger's value and get every row save denied.
 */
export default class EnrollmentLogRowSerializer extends ApplicationSerializer {
  override attrs = {
    hasFile: { serialize: false },
  };
}
```

### Transforms (`app/transforms/`)

Exactly five:

```ts
// boolean.ts, date.ts, number.ts, string.ts
export { BooleanTransform as default } from '@warp-drive/legacy/serializer/transform';
```

`null-timestamp.ts`:

```ts
export default class NullTimestampTransform extends Transform {
  deserialize(value: Date | Timestamp | null): Date | null {
    if (value instanceof Timestamp) return value.toDate();
    if (value instanceof FieldValue) return new Date(); // unsaved server timestamp
    return value;
  }

  serialize(value: unknown): Date | FieldValue | null {
    if (typeOf(value) === 'date' || value === null) return value as Date | null;
    return serverTimestamp();
  }
}
```

So `undefined` becomes `serverTimestamp()`. `BaseModel.save()` relies on that for
`createdAt`/`modifiedAt`, and the rules check `createdAt == request.time` /
`modifiedAt == request.time`. Give nullable timestamps `{ defaultValue: null }`.

### When to add an adapter or serializer

- New Firestore model: **none** — `application` handles it. Add a model serializer only for
  `attrs: { x: { serialize: false } }`.
- New Cloud Functions-backed resource: prefer `a3/builders/functions.ts` (JSON:API) for
  read-only data; add `app/adapters/<family>/<name>.ts` extending the family adapter only when
  records are saved through the store or the route differs (`pathForType`).
- Never put a Firebase ID token in a `headers` getter; `FirebaseAdapter.ajax()` and the
  `Auth` handler already attach it.
