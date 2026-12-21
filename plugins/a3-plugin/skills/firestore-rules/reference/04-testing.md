## Testing Rules and Abilities

Plugin policy: write these tests, never run them locally. Push the branch, open a
ready-for-review PR (CI skips drafts), and read CI.

### Rules tests (Firestore)

- Location: `functions/src/tests/rules/<collection-kebab>-test.ts`
  (e.g. `knowledge-hub-test.ts`, `clients-test.ts`, `carrier-levels-test.ts`).
- Framework: mocha (`describe`/`it`, global `before`/`after`) with `assertFails` /
  `assertSucceeds` from `@firebase/rules-unit-testing` and the modular
  `firebase/firestore` API. Not Jest.
- Harness: `functions/src/tests/rules/setup.ts` loads the real `firestore.rules` into the
  Firestore emulator under project id **`demo-rules`** (separate from the seeded
  `demo-project` data). It exports:

| Export | Use |
|--------|-----|
| `rulesEnv()` | the shared `RulesTestEnvironment` (cleaned up in a global `after`) |
| `seed(fn)` | write fixtures with rules disabled |
| `seedUser(uid, { isEnabled, permission, agency, status })` | create `users/{uid}`; defaults to enabled, non-admin |
| `as(uid)` / `anonymous()` | a `Firestore` acting as that user / signed out |
| `baseCreate(db, uid)` / `baseCreateAnonymous()` / `baseUpdate(db, uid)` | the base fields the rules expect |
| `storedBase(db, uid)` | base fields as an already-stored document has them |
| `uniq(prefix)` | unique ids so tests don't collide |

- **Registration:** add `import './rules/<name>-test.js';` to
  `functions/src/tests/index.ts` (ESM, `.js` suffix). A file that is not imported there
  never runs — check with `grep -n "rules/" functions/src/tests/index.ts`.
- CI: the "Test (Functions)" job runs `pnpm test:functions`
  (`firebase emulators:exec … "cd functions && pnpm test"`, which compiles with `tsc` and
  runs mocha over `lib/tests`).

Skeleton, modelled on `knowledge-hub-test.ts`:

```ts
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing';
import {
  collection,
  doc,
  getDocs,
  query,
  setDoc,
  where,
} from 'firebase/firestore';
import { anonymous, as, baseCreate, seedUser, uniq } from './setup.js';

describe('Rules | knowledgeHubCategories', function () {
  this.timeout(30_000);

  const admin = uniq('admin');
  const agent = uniq('agent');

  before(async function () {
    await seedUser(admin, { permission: { isAdmin: true } });
    await seedUser(agent);
  });

  const fields = () => ({
    title: 'Carrier Training',
    subtitle: null,
    order: 1000,
    isArchived: false,
  });

  it('lets an admin create one', async function () {
    const db = await as(admin);
    await assertSucceeds(
      setDoc(doc(db, 'knowledgeHubCategories', uniq('kh')), {
        ...fields(),
        ...baseCreate(db, admin),
      }),
    );
  });

  it('refuses a key outside the allowlist', async function () {
    const db = await as(admin);
    await assertFails(
      setDoc(doc(db, 'knowledgeHubCategories', uniq('kh')), {
        ...fields(),
        ...baseCreate(db, admin),
        type: 'carrier',
      }),
    );
  });

  it('lets an agent list only live records', async function () {
    const db = await as(agent);
    await assertSucceeds(
      getDocs(
        query(
          collection(db, 'knowledgeHubCategories'),
          where('isArchived', '==', false),
        ),
      ),
    );
    await assertFails(getDocs(collection(db, 'knowledgeHubCategories')));
  });

  it('refuses a signed-out visitor', async function () {
    await assertFails(getDocs(collection(await anonymous(), 'knowledgeHubCategories')));
  });
});
```

What to cover per block: each role you grant (admin with and without the flag, owner,
agency/group associate, other agent, disabled user, signed out); a key outside the
allowlist; a malformed field for `valid()`; the base-field rules (an update must keep
`createdBy`); every `unchanged(...)` pin; and each list query the app actually runs.
Updates should be written the way the adapter writes them:
`setDoc(ref, { ...fields, ...baseUpdate(db, uid) }, { merge: true })`.

There are no automated tests for `storage.rules` in A3.

### Ability unit tests (frontend)

- Location: `tests/unit/abilities/<model>-test.ts` (one per ability; many are only
  "it exists", the newer ones are behavioural).
- Pattern from `tests/unit/abilities/knowledge-hub-category-test.ts`:

```ts
import { module, test } from 'qunit';
import { setupTest } from 'a3/tests/helpers';
import type KnowledgeHubCategoryAbility from 'a3/abilities/knowledge-hub-category';

module('Unit | Ability | knowledge-hub-category', function (hooks) {
  setupTest(hooks);

  test('an agent reads categories but cannot change them', function (assert) {
    const ability = this.owner.lookup(
      'ability:knowledge-hub-category',
    ) as KnowledgeHubCategoryAbility;
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');

    currentUser['_user'] = store.push({
      data: { id: 'agent', type: 'user', attributes: { isEnabled: true } },
    });

    assert.true(ability.canRead);
    assert.false(ability.canCreate);
  });
});
```

- Set the user by pushing a `user` record with the `permission` map and flags you need
  (`attributes: { permission: { isAdmin: true, canReadClient: true } }`) and assigning it
  to `currentUser['_user']`. Set `ability.model` to a pushed/created record for
  model-scoped getters.
- CI runs these in the "Test (unit + integration)" job. See the `qunit-testing` skill
  for the wider test conventions.
