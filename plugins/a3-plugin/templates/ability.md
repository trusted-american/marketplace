---
name: ability
description: Template for an A3 ember-can 8 ability (Ability<M> / BaseAbility<M>, hasPermission with PermissionModel keys) plus the matching flat firestore.rules block, optional storage.rules block, rules test and ability unit test
---

# Ability + Rules Template

An ability only hides UI and guards routes. Firestore and Storage enforce access through
their rules, so **every change ships all four pieces together**: the ability, the rules
block, a rules test, and an ability unit test. Modelled on `app/abilities/knowledge-hub-category.ts`
(admin-managed) and `app/abilities/license.ts` (owner-scoped). Read `app/abilities/-ability.ts`
and `app/abilities/base.ts` first.

Placeholders: `{{model-name}}` is kebab-case (`knowledge-hub-category`), `{{ClassName}}` is
PascalCase, and `{{collection}}` is the camelCase plural (`knowledgeHubCategories`, derived
from the model name). The rules examples name the match variable `{docId}`; A3 usually uses
the camelCase singular instead (`{knowledgeHubCategory}`).

## 1. Ability (`app/abilities/{{model-name}}.ts`)

### Admin-managed, readable by enabled users

```ts
import type {{ClassName}}Model from 'a3/models/{{model-name}}';
import Ability from './-ability';

export default class {{ClassName}}Ability extends Ability<{{ClassName}}Model> {
  get canCreate(): boolean {
    return this.isAdmin;
  }

  /** Mirrors `isEnabled()` in the read rule. */
  get canRead(): boolean {
    return this.isAuthenticated && this.currentUser.user.isEnabled;
  }

  get canUpdate(): boolean {
    return this.isAdmin;
  }

  get canDelete(): boolean {
    return this.isAdmin;
  }
}
```

### Owner-scoped, with admin permission flags

```ts
import type {{ClassName}}Model from 'a3/models/{{model-name}}';
import BaseAbility from './base';

export default class {{ClassName}}Ability extends BaseAbility<{{ClassName}}Model> {
  get canCreate(): boolean {
    return this.hasPermission('canCreate{{ClassName}}') || !this.isAdmin;
  }

  get canRead(): boolean {
    return this.hasPermission('canRead{{ClassName}}') || this.isOwner;
  }

  get canUpdate(): boolean {
    return this.hasPermission('canUpdate{{ClassName}}') || this.isOwner;
  }

  get canDelete(): boolean {
    return this.hasPermission('canDelete{{ClassName}}');
  }

  get isOwner(): boolean {
    const { user } = this.currentUser;
    return this.model?.belongsTo('user').id() === user.id;
  }
}
```

- `hasPermission(key: keyof PermissionModel)` is true only for an **admin** who holds that
  flag. The key must already exist in `app/models/permission.ts`, or the file won't
  type-check. A new flag goes into `app/models/permission.ts`,
  `functions/src/models/permission.ts`, `app/components/editors/permission.gts` and
  `app/components/panes/permission.gts` in the same change. Otherwise reuse an existing flag
  or plain `isAdmin`.
- `isSuper` exists in abilities but has **no** rules helper. Don't gate a write on it unless
  the rules check `authUser().permission.isSuper` too.
- `BaseAbility` adds `isCreator` (`createdBy` equals the current user), as `app/abilities/note.ts` uses.
- Compare relationship ids with `belongsTo('x').id()`. Never compare a relationship
  (`model.createdBy`) to a string.
- `this.model` is `undefined` for `can "create {{model-name}}"` without a model; write
  getters that stay correct then.

Use it in templates with `import can from 'ember-can/helpers/can';` (`{{#if (can "update {{model-name}}" @model)}}`).
In a route, guard with:

```ts
beforeModel() {
  if (this.abilities.cannot('read {{model-name}}')) {
    throw new Error('ability-denied');
  }
}
```

(`@service declare abilities: Abilities;` with `import type Abilities from 'ember-can/services/abilities';`,
as `app/routes/admin/accounting/statements.ts` does.)

## 2. Rules block (`firestore.rules`)

Collections are **flat and top level**: no `match /{{collection}}/{id}/notes/...`, because
notes and files are their own collections, named from their model names (`clientNotes`,
`clientFiles`). List every attribute the model serializes. A save sends the whole
record, so a missing key denies every write.

```
    match /{{collection}}/{docId} {
      function valid() {
        return body().title is string
            && (body().description is string || body().description == null)
            && body().order is number
            && body().isArchived is bool
            && body().user is path;
      }
      allow create:
        if (hasPermission('canCreate{{ClassName}}') || isOwner('user', request.resource))
        && hasKeys(baseKeys().concat(['title', 'description', 'order', 'isArchived', 'user']))
        && baseCreate()
        && valid();
      allow read:
        if hasPermission('canRead{{ClassName}}')
        || isOwner('user', resource);
      allow update:
        if (hasPermission('canUpdate{{ClassName}}') || (isOwner('user', resource) && unchanged('user')))
        && changedKeys(baseKeys().concat(['title', 'description', 'order', 'isArchived', 'user']))
        && baseUpdate()
        && valid();
      allow delete:
        if hasPermission('canDelete{{ClassName}}');
    }
```

For the admin-managed variant, copy `match /knowledgeHubCategories/{knowledgeHubCategory}`:
`isAdmin()` on create, update and delete, and
`allow read: if isAdmin() || (isEnabled() && resource.data.isArchived == false);`.
Agent list queries must then filter on `isArchived == false`.

- Use only the real helpers: `isAuth`, `authUser`, `isAdmin`, `hasPermission`, `isEnabled`,
  `isOwner(ownerKey, resource)`, `body`, `hasKeys`, `changedKeys`, `unchanged`, `baseKeys`,
  `baseCreate`, `baseCreateAnonymous`, `baseUpdate`, plus the agency and group helpers.
  The `firestore-rules` skill lists them all (`reference/02-a3-helpers.md`).
- The ability and the rule must agree. If they differ, the UI offers an action that the
  rules deny, or hides one the rules allow.
- Every agent-side query must be provable by the read rule (`where('user', '==', ...)`,
  `where('isArchived', '==', false)`).
- Removing a field: keep it in the allowlist for one release and add a page under
  `docs/legacy/` (`docs/legacy/README.md`).

## 3. Storage block (only if the model extends `FileModel`) (`storage.rules`)

`FileModel` uploads to `<collection>/<id>/<name>`. An admin-managed upload
(`match /learningModules/...`):

```
    match /{{collection}}/{docId}/{x=**} {
      allow create: if isAdmin() && request.resource.contentType.matches('image/.*') && small();
      allow get: if isAuth();
      allow list: if false;
      allow update: if false;
      allow delete: if isAdmin();
    }
```

Owner-scoped files read the Firestore document with `firestore.get(...)`, as
`match /clientFiles/{clientFile}/{x=**}` does. Every block keeps `list` and `update` false.
See the `firestore-rules` skill, `reference/05-storage-rules.md`.

## 4. Rules test (`functions/src/tests/rules/{{model-name}}-test.ts`)

```ts
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing';
import { doc, getDoc, setDoc } from 'firebase/firestore';
import { as, baseCreate, seed, seedUser, storedBase, uniq } from './setup.js';

describe('Rules | {{model-name}}', function () {
  this.timeout(30_000);

  const admin = uniq('admin');
  const owner = uniq('owner');
  const other = uniq('other');

  before(async function () {
    await seedUser(admin, {
      permission: { isAdmin: true, canRead{{ClassName}}: true, canCreate{{ClassName}}: true },
    });
    await seedUser(owner);
    await seedUser(other);
  });

  it('lets the owner create their own record', async function () {
    const db = await as(owner);
    await assertSucceeds(
      setDoc(doc(db, '{{collection}}', uniq('x')), {
        title: 'Title',
        description: null,
        order: 1000,
        isArchived: false,
        user: doc(db, 'users', owner),
        ...baseCreate(db, owner),
      }),
    );
  });

  it("refuses another agent's record", async function () {
    const id = uniq('x');
    await seed(async (db) => {
      await setDoc(doc(db, '{{collection}}', id), {
        title: 'Title',
        description: null,
        order: 1000,
        isArchived: false,
        user: doc(db, 'users', owner),
        ...storedBase(db, owner),
      });
    });

    await assertFails(getDoc(doc(await as(other), '{{collection}}', id)));
    await assertSucceeds(getDoc(doc(await as(admin), '{{collection}}', id)));
  });
});
```

Register it in `functions/src/tests/index.ts` (`import './rules/{{model-name}}-test.js';`), or
it never runs. Cover read, list, create, update and delete for each role, plus a key outside
the allowlist and a malformed field (`functions/src/tests/rules/knowledge-hub-test.ts`). CI's
"Test (Functions)" job runs it against the emulator. Don't run it locally.

## 5. Ability unit test (`tests/unit/abilities/{{model-name}}-test.ts`)

```ts
import { module, test } from 'qunit';
import { setupTest } from 'a3/tests/helpers';
import type {{ClassName}}Ability from 'a3/abilities/{{model-name}}';

module('Unit | Ability | {{model-name}}', function (hooks) {
  setupTest(hooks);

  test('an agent without admin flags cannot delete', function (assert) {
    const ability = this.owner.lookup('ability:{{model-name}}') as {{ClassName}}Ability;
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');

    currentUser['_user'] = store.push({
      data: { id: 'agent', type: 'user', attributes: { isEnabled: true } },
    });

    assert.false(ability.canDelete);
  });
});
```

(Pattern from `tests/unit/abilities/knowledge-hub-category-test.ts`. CI runs it.)

Rules and indexes go live only when a human publishes a release. Never deploy them yourself.
