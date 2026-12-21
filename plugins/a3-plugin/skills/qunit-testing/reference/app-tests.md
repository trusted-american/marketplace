# App tests — copyable A3 patterns

Every example is condensed from a real file in the A3 repo (named above it). Open that file when you need
the rest.

## Acceptance: seed, sign in, act, assert the flash, clean up

`tests/acceptance/admin/accounting/statements/statement-test.ts`

```ts
import { module, test } from 'qunit';
import { click, fillIn, visit } from '@ember/test-helpers';
import { setupApplicationTest } from 'a3/tests/helpers';
import signIn from 'a3/tests/helpers/sign-in';
import { type Firestore, deleteDoc, doc, getFirestore, serverTimestamp, setDoc } from 'firebase/firestore';
import converter, { type Serialized } from 'a3/utils/converter';
import type StatementModel from 'a3/models/statement';

module('Acceptance | admin/accounting/statements/statement', function (hooks) {
  let db: Firestore;

  setupApplicationTest(hooks);

  hooks.beforeEach(async function () {
    const user = await signIn('cfries@taia.us', 'password');
    db = getFirestore();

    await setDoc(
      doc(db, 'statements', '1').withConverter(converter<Serialized<StatementModel>>()),
      {
        createdAt: serverTimestamp(),
        createdBy: doc(db, 'users', user.uid),
        modifiedAt: null,
        modifiedBy: null,
        // …every other field of the model, typed by Serialized<StatementModel>
      },
    );
  });

  hooks.afterEach(async function () {
    await deleteDoc(doc(db, 'statements', '1'));
  });

  test('notes work', async function (assert) {
    await visit('/admin/accounting/statements/1');

    await click('[data-test-notes] [data-test-create]');
    await fillIn('[data-test-notes] [data-test-content]', 'Test');
    await click('[data-test-notes] [data-test-save]');

    assert.dom('.flash-success').exists();
  });
});
```

`Serialized<Model>` makes the seed type-check against the model, so a missing field fails Lint rather
than the test. Seed ids must not collide with `emulator-data` or other modules; delete everything you
create.

## Acceptance: access for a non-admin

`tests/acceptance/admin/accounting/index-test.ts` — a second module in the same file:

```ts
module('Acceptance | admin/accounting | access', function (hooks) {
  setupApplicationTest(hooks);

  test('an agent is turned away from accounting', async function (assert) {
    await signIn('bar@gmail.com', 'foobar');

    await visit('/admin/accounting/bank-transactions');

    assert.strictEqual(currentURL(), '/a3');
  });
});
```

List pages: assert the DS hooks rather than counts that depend on seeded data —
`assert.dom('[data-test-heading]').exists()`, `assert.ok(find('[data-test-table]') ?? find('[data-test-placeholder]'))`.

Actions decorated with `@confirm` call `window.confirm`:

```ts
const originalConfirm = window.confirm;
window.confirm = () => true;
// … click the delete button …
window.confirm = originalConfirm;
```

## Integration (`.gts`): records, closure locals, real translations

`tests/integration/components/editors/carrier-fact-test.gts`

```gts
import { module, test } from 'qunit';
import { setupRenderingTest } from 'a3/tests/helpers';
import { fillIn, render } from '@ember/test-helpers';
import EditorsCarrierFact from 'a3/components/editors/carrier-fact';
import type CarrierFactModel from 'a3/models/carrier-fact';

module('Integration | Component | editors/carrier-fact', function (hooks) {
  setupRenderingTest(hooks);

  test('it renders', async function (assert) {
    const store = this.owner.lookup('service:store');
    const carrierFact = store.createRecord<CarrierFactModel>('carrier-fact', {});

    await render(<template><EditorsCarrierFact @model={{carrierFact}} /></template>);

    assert.dom('label[for="question"]').hasText('Question Required');
    assert.dom('[data-test-question]').isRequired();

    await fillIn('[data-test-question]', 'Is this a test question?');

    assert.strictEqual(carrierFact.question, 'Is this a test question?');
  });
});
```

Callbacks are closures; assert they fired with steps (`tests/integration/components/list-toolbar-test.gts`):

```gts
test('refresh runs once per click', async function (assert) {
  const onRefresh = () => {
    assert.step('refresh');
  };

  await render(
    <template>
      <ListToolbar
        @modelName="user"
        @modelNameTranslationSingular={{t "models.user.singular"}}
        @modelNameTranslationPlural={{t "models.user.plural"}}
        @onRefresh={{onRefresh}}
      />
    </template>,
  );

  await click('[data-test-refresh]');

  assert.verifySteps(['refresh']);
});
```

Changing args after render (`tests/integration/components/badges/client-address-type-test.gts`):

```gts
class State {
  @tracked type: ClientAddress['type'] = 'resident';
}
const state = new State();

await render(<template><BadgesClientAddressType @type={{state.type}} /></template>);
assert.dom().hasText('Resident');

state.type = 'billing';
await rerender();
assert.dom().hasText('Billing');
```

Arrays/objects for args: build them in TS (`const items: CarrierModel[] = [...]`) or import `array`/`hash` from
`@ember/helper` — neither is a built-in keyword in a strict-mode template.

Components that check abilities need a current user (`tests/integration/components/dropdowns/carrier-file-test.gts`):

```ts
hooks.beforeEach(function () {
  const store = this.owner.lookup('service:store');
  const currentUser = this.owner.lookup('service:current-user');

  currentUser['_user'] = store.createRecord<UserModel>('user', {});
});
```

Flashes in a rendering test (no `<Toasts />` is rendered) — `tests/integration/components/tma/purl-log-test.gts`:

```ts
const flashTypes = (owner: Owner): (string | undefined)[] =>
  owner.lookup('service:flash-messages').queue.map((flash) => flash.type);
```

Services can be replaced with a subclass registered in `beforeEach`
(`this.owner.register('service:store', StoreStub)` in `tests/integration/components/affiliation-picker-test.gts`).

Charts render SVG; wait before asserting (`tests/integration/components/charts/line-test.gts`):

```gts
await render(<template><ChartsLine @content={{series}} /></template>);
await waitForChart('[data-test-charts-line]'); // from 'a3/tests/helpers/echart'
assert.dom('[data-test-charts-line] svg').exists();
```

## Unit: model validation

`tests/unit/models/tma-referral-test.ts`

```ts
import { setupTest } from 'a3/tests/helpers';
import type TmaReferralModel from 'a3/models/tma-referral';
import { module, test } from 'qunit';

module('Unit | Model | tma referral', function (hooks) {
  setupTest(hooks);

  test('both sides of the pair are required', function (assert) {
    const store = this.owner.lookup('service:store');
    const model = store.createRecord<TmaReferralModel>('tma-referral', {});

    assert.false(model.validate());
    assert.true(model.errors.has('referrer'));
    assert.true(model.errors.has('user'));
  });
});
```

## Unit: abilities, one test per persona

`tests/unit/abilities/carrier-fact-test.ts`. The base ability (`app/abilities/-ability.ts`) reads
`currentUser.user.permission` (a plain attr on the user), and `hasPermission(flag)` is only true for admins.

```ts
import { module, test } from 'qunit';
import { setupTest } from 'a3/tests/helpers';
import type CarrierFactAbility from 'a3/abilities/carrier-fact';

module('Unit | Ability | carrier-fact', function (hooks) {
  setupTest(hooks);

  test('an admin with the carrier update flag can manage facts', function (assert) {
    const ability = this.owner.lookup('ability:carrier-fact') as CarrierFactAbility;
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');

    currentUser['_user'] = store.push({
      data: { id: 'admin', type: 'user', attributes: { permission: { isAdmin: true, canUpdateCarrier: true } } },
    });
    store.push({ data: { id: 'carrier', type: 'carrier' } });
    ability.model = store.push({
      data: { id: 'fact', type: 'carrier-fact', relationships: { carrier: { data: { id: 'carrier', type: 'carrier' } } } },
    });

    assert.true(ability.canCreate);
    assert.true(ability.canRead);
    assert.true(ability.canUpdate);
    assert.true(ability.canDelete);
  });

  test('an admin without the flag can only read', function (assert) {
    const ability = this.owner.lookup('ability:carrier-fact') as CarrierFactAbility;
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');

    currentUser['_user'] = store.push({
      data: { id: 'admin', type: 'user', attributes: { permission: { isAdmin: true } } },
    });

    assert.true(ability.canRead);
    assert.false(ability.canCreate);
    assert.false(ability.canUpdate);
    assert.false(ability.canDelete);
  });

  test('an agent can read but not change; a disabled agent cannot read', function (assert) {
    const ability = this.owner.lookup('ability:carrier-fact') as CarrierFactAbility;
    const store = this.owner.lookup('service:store');
    const currentUser = this.owner.lookup('service:current-user');

    currentUser['_user'] = store.push({
      data: { id: 'agent', type: 'user', attributes: { isEnabled: true } },
    });

    assert.true(ability.canRead);
    assert.false(ability.canCreate);
    assert.false(ability.canUpdate);
    assert.false(ability.canDelete);

    currentUser['_user'] = store.push({
      data: { id: 'agent', type: 'user', attributes: { isEnabled: false } },
    });

    assert.false(ability.canRead);
  });
});
```

Abilities that compare the model to the user (owner, agency principal) push the related records with
`relationships` too — see `tests/unit/abilities/agency-test.ts` (a local `signIn(owner, id, attributes)`
helper wrapping `store.push<UserModel>`).

## qunit-dom and @ember/test-helpers cheat sheet

```ts
assert.dom('[data-test-x]').exists();                // .exists({ count: 3 }), .doesNotExist()
assert.dom('[data-test-x]').hasText('Exact');        // .includesText('part'), .hasNoText()
assert.dom('[data-test-x]').hasValue('v');           // inputs and selects
assert.dom('[data-test-x]').isRequired();            // .isChecked(), .isDisabled(), .isFocused()
assert.dom('[data-test-x]').hasClass('disabled');    // DS link-buttons/dropdown items use the class
assert.dom('[data-test-x]').hasAttribute('href', '/a3/contacts');
assert.dom('[data-test-x]').isVisible();

await visit('/a3/contacts');             // authenticated.clients lives at /a3/contacts
await click('[data-test-save]');
await fillIn('[data-test-name]', 'Jo');
await select('[data-test-payment-frequency]', '1');  // native <select> (FormSelect)
await triggerEvent('[data-test-file]', 'change', { files: [file] });
await triggerKeyEvent('[data-test-search]', 'keydown', 'Enter');
await waitFor('[data-test-result]');
await waitUntil(() => find('[data-test-loaded]'));
await settled();
assert.strictEqual(currentURL(), '/admin/accounting');
assert.strictEqual(currentRouteName(), 'admin.enrollments.index');
```
