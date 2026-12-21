---
name: ember-power-select
description: Searchable selects in A3. Covers the design-system FormPowerSelect/FormPowerSelectMultiple (required @label/@id/@requiredLabel/@chooseLabel/@searchLabel args, belongsTo via setBelongsTo, groups, matcher, async search, @onCreate tags), A3's Algolia-backed FormPowerSelectAsync, and the selectChoose/selectSearch test helpers. ember-power-select 8 underneath
version: 0.2.0
---

# Searchable selects in A3 (ember-power-select 8)

A3 code **never imports `ember-power-select` components directly**. Nothing in `app/` imports from `ember-power-select`. Use one of three wrappers:

| Need | Component | Import |
|---|---|---|
| Pick one from a local list (or an async `@search`) | `FormPowerSelect` | `import { FormPowerSelect } from '@trusted-american/ember';` |
| Pick many / free-form tags | `FormPowerSelectMultiple` | `import { FormPowerSelectMultiple } from '@trusted-american/ember';` |
| Pick a record by **Algolia search** (users, agencies, clients, enrollments, carriers, groups, …) | `FormPowerSelectAsync` (A3-local) | `import FormPowerSelectAsync from 'a3/components/form/power-select-async';` (or `'../form/power-select-async'`) |

The dropdown renders into the `BasicDropdownWormhole` in `app/templates/application.gts`, which is configured by `setConfig({ rootElement })` in `app/app.ts`. You don't need to set that up.

## FormPowerSelect

Args (from `@trusted-american/ember/declarations/addon/components/form/power-select.d.ts`):

| Arg | Type | Notes |
|---|---|---|
| `@label`, `@id`, `@requiredLabel` | `string` | **Required** (from `FormInputArgs`). Pass `@requiredLabel={{t "buttons.required"}}` |
| `@chooseLabel` | `string` | **Required**: the placeholder. Pass `{{t "buttons.choose"}}` |
| `@searchLabel` | `string` | **Required**: the search box placeholder. Pass `{{t "buttons.search"}}` |
| `@selected` | `T \| null \| undefined` | **Required**. For a belongsTo, pass `@model.rel.content` |
| `@onChange` | `(selected: T) => void` | **Required** |
| `@options` | `(T \| Group<T>)[]` | Local options |
| `@search` | `(query) => T[] \| Promise<T[]>` | Async search (use with `perform`) |
| `@searchField` | `keyof T & string` | Field the default matcher searches, e.g. `"name"` |
| `@matcher` | `(value: T, query: string) => number` | Custom match: return `>= 0` to keep, `-1` to drop |
| `@onCreate` | `(query: string) => void` | Adds a "create" option (power-select-with-create, wired inside the DS) |
| `@isClearable`, `@isDisabled`, `@isRequired`, `@isInputOnly` | `boolean` | |
| `@help`, `@invalidLabel`, `@validLabel`, `@errors`, `@size`, `@verticalPosition` | | Same as other DS form inputs |
| `@loadingLabel`, `@noResultsLabel`, `@typeToSearchLabel` | `string` | Optional messages |

The block yields each option and renders both the options and the selected item. There is no `@placeholder` or `@allowClear`. Those are raw power-select names, and the DS maps them for you.

### belongsTo select (the most common shape)

From `app/components/editors/carrier-product.gts`:

```gts
import { fn } from '@ember/helper';
import { FormPowerSelect } from '@trusted-american/ember';
import { t } from 'ember-intl';
import PanesCarrier from '../panes/carrier';

<FormPowerSelect
  @options={{@carriers}}
  @selected={{@model.carrier.content}}
  @label={{t "models.carrier.singular"}}
  @id="carrier"
  @requiredLabel={{t "buttons.required"}}
  @searchField="name"
  @chooseLabel={{t "buttons.choose"}}
  @searchLabel={{t "buttons.search"}}
  @onChange={{fn @model.setBelongsTo "carrier"}}
  data-test-carrier
  as |carrier|
>
  <PanesCarrier @carrier={{carrier}} />
</FormPowerSelect>
```

`setBelongsTo` is defined on `app/models/-model.ts`. The `Panes*` components (`app/components/panes/`) are the standard way to render a record inside an option.

### Grouped options

Return `(T | Group<T>)[]`, where a group is `{ groupName, options }`:

```ts
import type { Group } from '@trusted-american/ember/components/form/power-select';

get users(): (UserModel | Group<UserModel>)[] {
  return [user, ...agencies.map(({ name, users }) => ({ groupName: name, options: sortBy(users.content?.slice() ?? [], 'name') }))];
}
```

See `app/components/editors/enrollment.gts` (`users`, `writers`, and the `matchProduct` matcher).

### Async search without Algolia

Pass an ember-concurrency task through `perform`. From `app/components/tma/ticket-context-fields.gts`:

```ts
import { restartableTask, timeout } from 'ember-concurrency';
import perform from 'ember-concurrency/helpers/perform';

searchContacts = restartableTask(async (term: string): Promise<TmaTicketContact[]> => {
  await timeout(DEBOUNCE);
  return this.findOwnedContacts(term);
});
// <FormPowerSelect @search={{perform this.searchContacts}} @isClearable={{true}} … />
```

## FormPowerSelectMultiple

These args are the same as `FormPowerSelect` with three differences: `@selected: T[]`, `@onChange: (selected: T[]) => void`, and **no `@searchLabel`**. The common A3 use is a free-form string list with `@options={{(array)}}` and `@onCreate`. From `app/components/editors/carrier-file.gts`:

```gts
import { array, fn } from '@ember/helper';
import { FormPowerSelectMultiple } from '@trusted-american/ember';

<FormPowerSelectMultiple
  @options={{(array)}}
  @selected={{@model.tags}}
  @label={{t "models.carrierFile.attrs.tags"}}
  @id="tags"
  @requiredLabel={{t "buttons.required"}}
  @chooseLabel={{t "buttons.choose"}}
  @onChange={{fn (mut @model.tags)}}
  @onCreate={{this.addTag}}
  data-test-tags
  as |tag|
>
  {{tag}}
</FormPowerSelectMultiple>
```

```ts
addTag = (tag: string) => {
  const { model } = this.args;
  model.tags = [...model.tags.filter((existing) => existing !== tag), tag]; // reassign, never push
};
```

`ember-power-select-with-create` is a dependency of the design system, not of A3. Use `@onCreate` and never import it.

## FormPowerSelectAsync (Algolia)

`app/components/form/power-select-async.gts` waits for `search.load()` (showing a `Spinner`). It then runs a `restartableTask` (600 ms debounce, 0 in tests) that calls `this.search.find(modelName, query)` against the Algolia index for that model. When the user picks a hit, it loads the real record with `store.request(findRecord(modelName, hit.objectID))` before calling `@onChange`.

Args: `@modelName` (a `Searchable` model name, see `Searchable` in `app/services/search.ts`), `@selected?`, `@onChange: (record | null) => void`, `@searchFilters?: Record<string, string>` (appended to the query as `key:value`), `@isDisabled`, `@isClearable`, `@onCreate`, plus `FormInputArgs` (`@label`, `@id`, `@requiredLabel` required). It supplies `@chooseLabel`/`@searchLabel` itself.

```gts
{{! app/components/editors/affiliation.gts }}
<FormPowerSelectAsync
  @modelName="user"
  @selected={{@model.writingAgent.content}}
  @label={{t "models.affiliation.attrs.writingAgent"}}
  @id="writingAgent"
  @isRequired={{true}}
  @requiredLabel={{t "buttons.required"}}
  @onChange={{fn @model.setBelongsTo "writingAgent"}}
  data-test-writing-agent
  as |user|
>
  <PanesUser @user={{user}} />
</FormPowerSelectAsync>
```

The block receives either an Algolia hit (`FindResponseHit<T>`) or the real record, so render only fields that both have. `@searchFilters` example: `clientSearchFilters` in `app/components/editors/client.gts` returns `{ 'user.id': user.id }`.

## Testing

```ts
import { selectChoose, selectSearch } from 'ember-power-select/test-support';

await selectChoose('[data-test-carrier]', 'Test Carrier', 0);          // local options: pick by text

await selectSearch('[data-test-user]', 'Fries, Charles');               // async: type a query…
await selectChoose('[data-test-user]', '.ember-power-select-option', 0); // …then pick by index
```

- Target the `data-test-*` attribute you put on the select. The DS also adds `data-test-form-power-select`.
- `clickTrigger` lives at `ember-power-select/test-support/helpers` (`tests/integration/components/affiliation-picker-test.gts`).
- For `FormPowerSelectAsync` in acceptance tests, register a stub `search` service whose `load()` resolves and whose `find()` returns `{ data: [{ objectID: '<emulator record id>' }], pages: 0 }`. See `tests/acceptance/admin/accounting/statements/index-test.ts`. The id must exist in `emulator-data` so `findRecord` resolves.
