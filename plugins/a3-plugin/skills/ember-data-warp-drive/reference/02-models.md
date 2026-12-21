## Models

All model decorators and types come from `@warp-drive/legacy/model`:

```ts
import {
  type AsyncBelongsTo,
  type AsyncHasMany,
  attr,
  belongsTo,
  hasMany,
} from '@warp-drive/legacy/model';
import type { Type } from '@warp-drive/core/types/symbols';
```

### Choosing the base class

```
@warp-drive/legacy/model  Model
  └── app/models/-model.ts        _Model   (@modelValidator, _modelName, toJSON, setBelongsTo)
        └── app/models/base.ts    BaseModel (createdAt/By, modifiedAt/By, save() stamping)
              ├── app/models/file.ts  FileModel  (Cloud Storage upload/delete)
              ├── app/models/note.ts  NoteModel  (content)
              └── order.ts, producer.ts … (feature bases)
```

| Extend | When | Examples |
|---|---|---|
| `BaseModel` (`./base`) | **Default for a new Firestore collection.** Rules then use `baseKeys()` / `baseCreate()` / `baseUpdate()`. | `knowledge-hub-category`, `statement`, `resource` |
| `FileModel` (`./file`) | Attachment records (`<parent>-file`) | `client-file`, `enrollment-file`, `ticket-file` |
| `NoteModel` (`./note`) | Note records (`<parent>-note`) | `client-note`, `contract-note`, `user-note` |
| `Model` from `./-model` | Older reference collections without base fields | `state`, `product`, `brand`, `organization` |
| `Model` from `@warp-drive/legacy/model` | Shapes embedded in another document via `@attr`, and REST-backed models | `permission`, `address`, `phone`; `stripe/*`, `ritter/*`, `mailgun/*` |

### `_Model` (`app/models/-model.ts`)

```ts
interface _Model extends ValidatedModel, Model {}

@modelValidator
class _Model extends Model {
  // get _modelName(): TypeFromInstance<this>   e.g. 'client-note'
  // toJSON(options?: SerializerOptions): ObjectValue   JSONSerializer output
  setBelongsTo = <K extends keyof this, V extends this[K]>(
    key: K,
    value: Awaited<V>,
  ) => {
    this[key] = value;
  };
}

export default _Model;
```

`setBelongsTo` assigns a resolved record to an `AsyncBelongsTo` without casts and is used
directly from templates: `@onChange={{fn @model.setBelongsTo "writingAgent"}}`.

### `BaseModel` (`app/models/base.ts`)

```ts
export default class BaseModel extends Model {
  @service declare session: Session;
  @service declare currentUser: CurrentUser;

  @attr('null-timestamp') declare createdAt: Date | undefined;
  @belongsTo<UserModel>('user', { async: true, inverse: null })
  declare createdBy: AsyncBelongsTo<UserModel>;

  @attr('null-timestamp', { defaultValue: null }) declare modifiedAt: Date | null | undefined;
  @belongsTo<UserModel>('user', { async: true, inverse: null })
  declare modifiedBy: AsyncBelongsTo<UserModel | null>;

  // get shortID(): string       4 chars after the id prefix
  // get changedKeys(): string[]  dirty attribute names ([] when new)

  override save() {
    // new:     createdAt = undefined; createdBy = current user (when signed in)
    // existing: modifiedAt = undefined; modifiedBy = current user (when signed in)
    return super.save();
  }
}
```

`undefined` timestamps serialize to `serverTimestamp()` (`null-timestamp` transform), and
`ApplicationSerializer` drops `createdAt` from update payloads. Never set these four fields
yourself. Signed-out creates (the public client form) write `createdBy: null`, which the
rules accept only through `baseCreateAnonymous()`.

### `FileModel` (`app/models/file.ts`)

```ts
export default class FileModel extends BaseModel {
  @attr('string') declare url: string | File;
  @attr('string') declare name: string | undefined;
  @attr('number') declare size: number;
  @tracked isUploading = false;
  protected storesPath = false;
  // save():          uploads `url` when it is a File, then sets url + size
  // destroyRecord(): deletes the Storage object, then the document
}
```

- Upload path is `<collectionName>/<record id>/<name>` (`uploadFile()` in the same file), which
  is what `storage.rules` matches (`match /clientFiles/{clientFile}/{x=**}`).
- `storesPath = true` stores the object path instead of a `getDownloadURL()` token, so reads
  go through `storage.rules` (`a3/utils/storage-file`). Set it for anything carrying member
  PHI — `enrollment-file`, `enrollment-log`, `enrollment-log-row-file` do:

  ```ts
  protected override storesPath = true;
  ```
- `uploadFile(record, attr, path, options?)` and `deleteFile(record, attr, removePreviousValue?)`
  are exported for models with several file attributes (`app/models/resource.ts`).

### `NoteModel` (`app/models/note.ts`)

```ts
export default class NoteModel extends BaseModel {
  @attr('string') declare content: string;
  @tracked isEditing = false;
}
```

Concrete notes add only the parent relationship (`app/models/client-note.ts`):

```ts
export default class ClientNoteModel extends NoteModel {
  @belongsTo<ClientModel>('client', { async: true, inverse: 'notes' })
  declare client: AsyncBelongsTo<ClientModel>;

  declare [Type]: 'client-note';
}
```

### Attributes

```ts
@attr('string') declare title: string;
@attr('string') declare subtitle: string | null;
@attr('number') declare order: number;
@attr('boolean', { defaultValue: false }) declare isArchived: boolean;
@attr('date') declare created: Date;                       // Stripe models
@attr('null-timestamp', { defaultValue: null }) declare sentAt: Date | null; // nullable timestamp
@attr({ defaultValue: () => [] }) declare tags: string[];   // untyped: arrays and maps
@attr({ defaultValue: () => ({}) }) declare permission: PermissionModel; // embedded map
@attr<BooleanTransform>('boolean', { allowNull: true }) declare isJIT: boolean | null;
```

- Transforms available: `string`, `number`, `boolean`, `date`, `null-timestamp`.
- `null-timestamp` writes `serverTimestamp()` for any value that is not a `Date` or `null`, so
  a nullable timestamp needs `{ defaultValue: null }` (as `statement.sentAt` has) or a new
  record is saved with "now".
- Untyped `@attr()` stores arrays/maps as-is; use a factory `defaultValue`.
- `BooleanTransform` is a type import from `@warp-drive/legacy/serializer/transform`
  (`app/models/carrier.ts`, `app/models/client.ts`).
- Embedded shapes are typed with `Model` subclasses (`PermissionModel`, `AddressModel`,
  `PhoneModel`) but are never their own collection.

### Relationships

```ts
@belongsTo<UserModel>('user', { async: true, inverse: 'clients' })
declare user: AsyncBelongsTo<UserModel>;

@hasMany<ClientNoteModel>('client-note', { async: true, inverse: 'client' })
declare notes: AsyncHasMany<ClientNoteModel>;
```

- Always pass the generic and `async: true`.
- `inverse` is the **property name** on the other model (camelCase: `'notes'`,
  `'paymentIntent'`, `'websiteOrders'`), or `null` for one-way links. Never a kebab model name.
- A `belongsTo` is stored as a Firestore `DocumentReference`; a `hasMany` is never stored — it
  is a query (see `ember-cloud-firestore`).

#### hasMany `filter` and `buildReference`

`filter` narrows the inverse query; `buildReference` replaces it (pair it with `inverse: null`):

```ts
@hasMany<EnrollmentModel>('enrollment', {
  async: true,
  inverse: 'client',
  filter: (ref: Query) =>
    query(ref, where('isArchived', '==', false), orderBy('createdAt', 'desc')),
})
declare enrollments: AsyncHasMany<EnrollmentModel>;
```
(`app/models/client.ts`)

```ts
@hasMany<CarrierFileModel>('carrier-file', {
  async: true,
  inverse: null,
  buildReference: (db: Firestore, carrier: CarrierModel) =>
    query(
      collection(db, 'carrierFiles'),
      where('carrier', '==', doc(db, 'carriers', carrier.id!)),
      where('isPublic', '==', true),
      where('isArchived', '==', false),
      orderBy('createdAt', 'desc'),
    ),
})
declare publicFiles: AsyncHasMany<CarrierFileModel>;
```
(`app/models/carrier.ts`; imports `type Firestore, type Query, collection, doc, orderBy, query, where` from `firebase/firestore`)

A hasMany that a non-admin can load must be query-able under the rules — `client.ts`'s
`membershipEnrollments` adds `where('user', '==', …)` unless the viewer is an admin with
`canReadEnrollment`, because the `enrollments` rule rejects a list that could return another
agent's enrollment.

#### Reading relationships

- In code: `const client = await enrollment.client;`
- Foreign key without a fetch: `row.belongsTo('log').id()`; cached value: `.value()`.
- In templates: `<Await @promise={{@model.files}}>` or `maybe-empty-async`.

### The `[Type]` brand

Most models end with `declare [Type]: '<model-name>';` (type import from
`@warp-drive/core/types/symbols`). It lets `findRecord<ClientModel>('client', id)`,
`createRecord<T>`, `getCount<T>` and `TypeFromInstance<T>` check the model-name string. Add it
to every new model.

### Validations

Declare `validations: ValidationsConfig = { … }` on the model (type from
`ember-model-validator`); `_Model` already applies `@modelValidator`. See the
`ember-model-validator` skill.

### IDs

`ApplicationAdapter.generateIdForRecord` returns
`` `${type.substring(0, ID_PREFIX_LENGTH)}_${<Firestore auto-id>}` `` with
`ID_PREFIX_LENGTH = 4`, e.g. `clie_` + 20 characters. The prefix is not unique per model
(`client` and `client-note` both give `clie_`), so never parse a type out of an id. Types
containing `/` (`stripe/customer`) get `null` — their ids come from the remote API.

### Record state

`isNew`, `hasDirtyAttributes`, `dirtyType`, `isSaving` (FileModel also counts
`isUploading`), `isDeleted`, `isValid`, `isError`, `isLoaded`, `isEmpty`, `isReloading`,
`adapterError`, `errors`, `changedAttributes()`, `rollbackAttributes()`, `reload()`,
`unloadRecord()`. `BaseModel.changedKeys` lists dirty attribute names.

### Don'ts

- No `@ember-data/model` imports, no STI/type-discriminator subclasses, no mixins.
- No Firestore subcollections: child records are flat top-level collections
  (`clientNotes`, `clientFiles`) pointing at the parent with a `belongsTo`.
- Fields written only by Cloud Functions triggers must be `serialize: false` in the model's
  serializer (`app/serializers/enrollment-log-row.ts`) or every save is denied by the rules
  allowlist and clobbers the trigger's value.
