---
name: qunit-test
description: Templates for generating A3 tests — acceptance (.ts, signIn + emulator seeding), integration (.gts, closure locals), unit model and behavioural ability tests, and mocha Cloud Functions tests
---

# A3 Test Templates

Placeholders are `{{CamelCase}}` / `{{kebab-case}}` tokens listed here; every other `{{…}}` is real
Glimmer syntax.

| Token | Example |
|---|---|
| `{{routePath}}` | `admin/accounting/statements/statement` (also the module name — it picks the CI partition) |
| `{{routeUrl}}` | `/admin/accounting/statements/1` |
| `{{collection}}` | `statements` (Firestore collection, camelCase plural) |
| `{{ModelName}}` / `{{model-name}}` | `Statement` / `statement` |
| `{{componentPath}}` / `{{ComponentName}}` | `editors/carrier-fact` / `EditorsCarrierFact` |
| `{{field}}` | a `data-test-*` hook the component adds |
| `{{exportName}}`, `{{input}}`, `{{expected}}` | a util export and one case for it |

Import setup functions from `a3/tests/helpers`, never `ember-qunit`. Full patterns and the reasons behind
them: `skills/qunit-testing/`.

## Acceptance Test

```ts
// tests/acceptance/{{routePath}}-test.ts
import { module, test } from 'qunit';
import { click, currentURL, fillIn, visit } from '@ember/test-helpers';
import { setupApplicationTest } from 'a3/tests/helpers';
import signIn from 'a3/tests/helpers/sign-in';
import { type Firestore, deleteDoc, doc, getFirestore, serverTimestamp, setDoc } from 'firebase/firestore';
import converter, { type Serialized } from 'a3/utils/converter';
import type {{ModelName}}Model from 'a3/models/{{model-name}}';

module('Acceptance | {{routePath}}', function (hooks) {
  let db: Firestore;

  setupApplicationTest(hooks);

  hooks.beforeEach(async function () {
    const user = await signIn('cfries@taia.us', 'password'); // seeded admin fixture
    db = getFirestore();

    await setDoc(
      doc(db, '{{collection}}', 'test-{{model-name}}').withConverter(
        converter<Serialized<{{ModelName}}Model>>(),
      ),
      {
        createdAt: serverTimestamp(),
        createdBy: doc(db, 'users', user.uid),
        modifiedAt: null,
        modifiedBy: null,
        // …every remaining field of the model (Serialized<> makes the compiler list them)
      },
    );
  });

  hooks.afterEach(async function () {
    // emulator writes persist for the whole run — remove everything this module created
    await deleteDoc(doc(db, '{{collection}}', 'test-{{model-name}}'));
  });

  test('it renders the page', async function (assert) {
    await visit('{{routeUrl}}');

    assert.strictEqual(currentURL(), '{{routeUrl}}');
    assert.dom('[data-test-heading]').exists();
  });

  test('it saves an edit', async function (assert) {
    await visit('{{routeUrl}}');

    await fillIn('[data-test-{{field}}]', 'New value');
    await click('[data-test-save]'); // EditorToolbar's submit button

    assert.dom('.flash-success').exists();
  });
});

module('Acceptance | {{routePath}} | access', function (hooks) {
  setupApplicationTest(hooks);

  test('an agent is turned away', async function (assert) {
    await signIn('bar@gmail.com', 'foobar'); // seeded non-admin fixture

    await visit('{{routeUrl}}');

    assert.strictEqual(currentURL(), '/a3');
  });
});
```

Variations: power selects use `selectChoose` / `selectSearch` from
`ember-power-select/test-support`; `@confirm` actions need `window.confirm = () => true` (restore it).

## Integration (Component) Test

```gts
// tests/integration/components/{{componentPath}}-test.gts
import { module, test } from 'qunit';
import { click, render } from '@ember/test-helpers';
import { setupRenderingTest } from 'a3/tests/helpers';
import {{ComponentName}} from 'a3/components/{{componentPath}}';
import type {{ModelName}}Model from 'a3/models/{{model-name}}';
import type UserModel from 'a3/models/user';

module('Integration | Component | {{componentPath}}', function (hooks) {
  setupRenderingTest(hooks);

  hooks.beforeEach(function () {
    // only if the component (or an ability it checks) reads the current user
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');
    currentUser['_user'] = store.createRecord<UserModel>('user', {});
  });

  test('it renders', async function (assert) {
    const store = this.owner.lookup('service:store');
    const model = store.createRecord<{{ModelName}}Model>('{{model-name}}', {});

    await render(<template><{{ComponentName}} @model={{model}} /></template>);

    assert.dom('[data-test-{{field}}]').exists();
  });

  test('it calls back', async function (assert) {
    const store = this.owner.lookup('service:store');
    const model = store.createRecord<{{ModelName}}Model>('{{model-name}}', {});
    const onSave = () => {
      assert.step('save');
    };

    await render(<template><{{ComponentName}} @model={{model}} @onSave={{onSave}} /></template>);
    await click('[data-test-save]');

    assert.verifySteps(['save']);
  });
});
```

Values the template uses are closure locals — no `this.set`. For values that change after render use a
local class with `@tracked` fields and `await rerender()`. Rendering tests have no `<Toasts />`; check
flashes via `this.owner.lookup('service:flash-messages').queue`.

## Unit Test (Model)

```ts
// tests/unit/models/{{model-name}}-test.ts
import { module, test } from 'qunit';
import { setupTest } from 'a3/tests/helpers';
import type {{ModelName}}Model from 'a3/models/{{model-name}}';

module('Unit | Model | {{model-name}}', function (hooks) {
  setupTest(hooks);

  test('it exists', function (assert) {
    const store = this.owner.lookup('service:store');
    const model = store.createRecord<{{ModelName}}Model>('{{model-name}}', {});
    assert.ok(model);
  });

  test('it validates required fields', function (assert) {
    const store = this.owner.lookup('service:store');
    const model = store.createRecord<{{ModelName}}Model>('{{model-name}}', {});

    assert.false(model.validate());
    // assert.true(model.errors.has('<attr>')) for each required attr
  });
});
```

Drop the validation test for models without `validations`.

## Unit Test (Ability)

The base ability reads `currentUser.user.permission`; permission flags count only for admins. Test the
three personas and all four getters.

```ts
// tests/unit/abilities/{{model-name}}-test.ts
import { module, test } from 'qunit';
import { setupTest } from 'a3/tests/helpers';
import type Owner from '@ember/owner';
import type { ObjectValue } from '@warp-drive/core/types/json/raw';
import type {{ModelName}}Ability from 'a3/abilities/{{model-name}}';
import type UserModel from 'a3/models/user';

// as in tests/unit/abilities/agency-test.ts
function signIn(owner: Owner, attributes: ObjectValue): UserModel {
  const store = owner.lookup('service:store');
  const currentUser = owner.lookup('service:current-user');
  const user = store.push<UserModel>({ data: { id: 'user', type: 'user', attributes } });
  currentUser['_user'] = user;
  return user;
}

module('Unit | Ability | {{model-name}}', function (hooks) {
  setupTest(hooks);

  test('an admin with the flag can manage it', function (assert) {
    const ability = this.owner.lookup('ability:{{model-name}}') as {{ModelName}}Ability;
    signIn(this.owner, { permission: { isAdmin: true, canUpdate{{ModelName}}: true } });

    assert.true(ability.canCreate);
    assert.true(ability.canRead);
    assert.true(ability.canUpdate);
    assert.true(ability.canDelete);
  });

  test('an admin without the flag cannot change it', function (assert) {
    const ability = this.owner.lookup('ability:{{model-name}}') as {{ModelName}}Ability;
    signIn(this.owner, { permission: { isAdmin: true } });

    assert.false(ability.canCreate);
    assert.false(ability.canUpdate);
    assert.false(ability.canDelete);
  });

  test('a non-admin agent cannot change it', function (assert) {
    const ability = this.owner.lookup('ability:{{model-name}}') as {{ModelName}}Ability;
    signIn(this.owner, { isEnabled: true });

    assert.false(ability.canCreate);
    assert.false(ability.canUpdate);
    assert.false(ability.canDelete);
  });
});
```

Replace `canUpdate{{ModelName}}` with the flags the ability really checks (`app/models/permission.ts`),
fill in the `canRead` expectations from the ability, and set `ability.model = store.push<…>(…)` (with
`relationships`) when a getter reads the model.

## Cloud Functions Test (mocha)

```ts
// functions/src/tests/utils/{{model-name}}-test.ts — then add
// `import './utils/{{model-name}}-test.js';` to functions/src/tests/index.ts, or it never runs
import assert from 'node:assert/strict';
import { {{exportName}} } from '../../utils/{{model-name}}.js';

describe('Utils | {{model-name}} | {{exportName}}', function () {
  it('works', function () {
    assert.deepEqual({{exportName}}({{input}}), {{expected}});
  });
});
```

Triggers: `const { wrap } = test()` from `firebase-functions-test`, then `await wrap(handler)({ data })`.
Rules: helpers from `functions/src/tests/rules/setup.ts`. See
`skills/qunit-testing/reference/functions-tests.md`.
