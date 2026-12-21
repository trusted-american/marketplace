## Ability Patterns (`app/abilities/`)

One file per model, named like the model (`client-note.ts` → `ability:client-note`,
`stripe/customer.ts` → `"read stripe/customer"`). Getters are `canCreate`, `canRead`,
`canUpdate`, `canDelete` plus extra verbs (`canMerge`, `canPublish`, `canReassign`) that
templates call as `(can "merge client" @model)`.

Every getter should grant what the matching `firestore.rules` block grants — see the
`firestore-rules` skill. Write a comment when the ability deliberately differs (A3's
abilities do: "Mirrors the `clientNotes` create rule, which is narrower than read").

### Choosing the base class

| Base | Use when |
|------|----------|
| `Ability<M>` from `./-ability` | access depends on admin/flags/other abilities only (`event.ts`, `knowledge-hub-category.ts`) |
| `BaseAbility<M>` from `./base` | the record is a `BaseModel` and you need `isCreator` or plan to add `isOwner` (`client.ts`, `statement.ts`, `note.ts`) |
| a shared parent (`NoteAbility`, `FileAbility<T>`) | the model extends `NoteModel`/`FileModel` — e.g. `ClientNoteAbility extends NoteAbility {}` |

### 1. Admin flag or agent with full access (reads)

`app/abilities/statement.ts`:

```ts
get canRead(): boolean {
  const { user } = this.currentUser;
  return (
    this.hasPermission('canReadStatement') ||
    (!this.isAdmin && user.hasFullAccess)
  );
}
```

`!this.isAdmin && …` is intentional: an admin without the flag is refused, an agent
falls through to the ownership-scoped rule (their queries are owner-filtered).

### 2. Flag or owner (writes)

`app/abilities/client.ts`:

```ts
get canUpdate(): boolean {
  return (
    (this.hasPermission('canUpdateClient') || this.isOwner) &&
    !this.model?.isSaving
  );
}

get isOwner(): boolean {
  const { user } = this.currentUser;
  return user.id === this.model?.belongsTo('user').id();
}
```

Read reference ids with `belongsTo('x').id()` — synchronous, no fetch. Never compare
`model.createdBy === user.id`: `createdBy` is an async relationship, not an id.

### 3. Creator-based (notes)

`app/abilities/note.ts`:

```ts
export default class NoteAbility extends BaseAbility<NoteModel> {
  get canCreate(): boolean {
    return Boolean(this.model?.content && this.model.hasDirtyAttributes);
  }

  readonly canRead = true;

  get canUpdate(): boolean {
    return this.canCreate && (this.isAdmin || this.isCreator);
  }

  get canDelete(): boolean {
    return this.isAdmin || this.isCreator;
  }
}
```

### 4. Flat grants

`readonly canRead = true;` / `readonly canDelete = false;` when the answer never
depends on state (the rules then do the scoping). Common for child records whose parent
already gated the page (`client-file.ts` grants all four).

### 5. Composition

Delegate instead of duplicating logic:

```ts
get canRead(): boolean {
  return (this.abilities.abilityFor('client') as ClientAbility).canRead;
}
```

`statement.ts` requires child abilities for `canDelete` (`statement-note`, `event`).

### 6. Multi-flag actions

`ClientAbility.canMerge` needs `canReadClient`, `canUpdateClient`, `canReadEnrollment`
and `canUpdateEnrollment`, and says it mirrors `MERGE_PERMISSIONS` in
`functions/src/utils/client-merge.ts` — keep server-side checks and the ability in one
place each and point at each other.

### 7. Signed-out callers

`currentUser.user` asserts it is loaded. An ability that can run on a public page must
check the session first (`client.ts`):

```ts
@service declare session: Session;

get canCreate(): boolean {
  if (!this.session.isAuthenticated) {
    return true; // client intake form
  }
  // …
}
```

### Using abilities outside templates

```ts
// route guard
if (this.abilities.cannot('read statement')) {
  throw new Error('ability-denied');
}

// with a model
this.abilities.can('update client', client);

// conditional data loading (app/routes/admin/users/user.ts)
this.abilities.can('read statement')
  ? this.store.getSum<StatementModel>('statement', 'amount', (db) => [
      where('user', '==', doc(db, 'users', user_id)),
    ])
  : Promise.resolve(0);
```

### Testing

Unit tests live in `tests/unit/abilities/<model>-test.ts`. Push a `user` record with the
`permission` map you need, assign it to `currentUser['_user']`, set `ability.model` to a
pushed record when a getter reads the model, and assert each role. Full example in the
`firestore-rules` skill's testing reference (`knowledge-hub-category-test.ts`).
