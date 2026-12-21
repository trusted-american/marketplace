---
name: ember-keyboard-sortable
description: ember-keyboard 9 (onKey helper/modifier, keyDown test helper, A3's local type shims, the real "/", Enter and cmd+Enter shortcuts) and ember-sortable 5 (sortableGroup/sortableItem/sortableHandle modifiers via A3's Reorder component, drag test helper) reference for A3
version: 0.2.0
---

# ember-keyboard and ember-sortable in A3

Both addons are used in only a handful of places. Copy the existing call sites rather than reaching for the full addon API.

| Addon | Version | Where A3 uses it |
|---|---|---|
| `ember-keyboard` | 9.0 | `app/components/global-search-input.gts`, `app/components/list-toolbar.gts`, `app/components/recent-records.gts` |
| `ember-sortable` | 5.3 | `app/components/reorder.gts` only. Everything else reuses `Reorder` |

---

## ember-keyboard

### Imports and types

ember-keyboard 9 ships **no TypeScript declarations**. A3 adds its own shims in `types/ember-keyboard/`, and they cover only:

| Import | Shim | Use |
|---|---|---|
| `import onKey from 'ember-keyboard/helpers/on-key';` | `types/ember-keyboard/helpers/on-key.d.ts` | Global shortcut, renders nothing |
| `import onKeyModifier from 'ember-keyboard/modifiers/on-key';` | `types/ember-keyboard/modifiers/on-key.d.ts` | Shortcut bound to an element |
| `import { keyDown } from 'ember-keyboard/test-support/test-helpers';` | `types/ember-keyboard/test-support/test-helpers.d.ts` | Tests (`keyDown`, `keyUp`, `keyPress`) |

A3 imports the modifier as `onKeyModifier` so it doesn't clash with the helper. The `@keyResponder`/`@onKey` class decorators and the `if-key` helper exist in the addon, but A3 doesn't use them and has no types for them. To use one, first add a shim under `types/ember-keyboard/`. Note that an `@onKey` method on a class that lacks `@keyResponder` never fires.

### Helper: global shortcut

The helper registers with the `keyboard` service while it is rendered and unregisters when it is torn down. From `app/components/global-search-input.gts`:

```gts
import onKey from 'ember-keyboard/helpers/on-key';

const focus = (event: KeyboardEvent) => {
  const { target } = event;
  if (!(target instanceof HTMLElement)) {
    throw new Error();
  }
  if (target.tagName !== 'BODY') {
    return; // don't steal "/" while the user is typing in a field
  }
  event.preventDefault();
  document.getElementById('globalSearch')?.focus();
};

// in the component's <template>:
{{onKey "/" focus}}
```

Named args (from the addon source): `event` (default `'keydown'`), `activated` (default `true`), `priority` (default `0`).

### Modifier: shortcut on an element

On an `input`, `select`, or `textarea`, the modifier fires **only while that element is focused** (`onlyWhenFocused` defaults to `true` for those tags). If you omit the callback, it clicks the element. From `app/components/list-toolbar.gts`:

```gts
import { fn } from '@ember/helper';
import { on } from '@ember/modifier';
import onKeyModifier from 'ember-keyboard/modifiers/on-key';

// inside <template>, on the SearchInput (which spreads ...attributes onto its <input>):
{{onKeyModifier "Enter" (fn @onSearch this.searchQuery)}}
{{on "focusout" (fn @onSearch this.searchQuery)}}
```

Named args in the shim: `activated`, `event`, `priority`, `onlyWhenFocused`.

### Key combos

Use `KeyboardEvent.key` names joined with `+`: `"Enter"`, `"/"`, `"Escape"`, `"shift+KeyA"`. `cmd` resolves to `meta` on macOS and `ctrl` elsewhere (`dist/utils/get-cmd-key.js`), so `"cmd+Enter"` works on both.

### Shortcuts that exist in A3

| Combo | File | Effect |
|---|---|---|
| `/` | `app/components/global-search-input.gts` | Focuses `#globalSearch` when nothing else has focus |
| `Enter` | `app/components/global-search-input.gts` | Runs `@onSearch` from the global search input |
| `Enter` | `app/components/list-toolbar.gts` | Runs `@onSearch` with the list's query |
| `cmd+Enter` | `app/components/recent-records.gts` | Toggles the `hideRecentRecords` local-storage flag, which shows or hides the Recent Records panel |

`list-toolbar.gts` also has a commented-out `{{! onKey "n"}}` on its Create button. It is not active.

Before you add a global shortcut, check this table for collisions. Keep the `tagName !== 'BODY'` guard for printable keys so the shortcut doesn't fire while the user is typing.

### Testing

```ts
import { keyDown } from 'ember-keyboard/test-support/test-helpers';

await fillIn('[data-test-search-input]', 'query');
await keyDown('Enter');
```

Real examples:
- `tests/integration/components/global-search-input-test.gts`
- `tests/integration/components/recent-records-test.gts`: `keyDown('cmd+Enter')` toggles the panel, asserted with `assert.dom('[data-test-recent-records]')`.
- `tests/acceptance/admin-test.ts`: Enter in the global search navigates to `/admin/search?query=test`.

---

## ember-sortable

### Modifiers only

ember-sortable 5 has **no components**. There is no `<SortableGroup>` or `<SortableItem>`. It exports three modifiers, imported by path:

```ts
import sortableGroup from 'ember-sortable/modifiers/sortable-group';
import sortableHandle from 'ember-sortable/modifiers/sortable-handle';
import sortableItem from 'ember-sortable/modifiers/sortable-item';
```

| Modifier | Key named args (from `declarations/modifiers/*.d.ts`) |
|---|---|
| `sortableGroup` | `onChange: (items: T[], dragged: T \| undefined) => void` (required), `groupName`, `direction` (`'x' \| 'y' \| 'grid'`), `disabled`, `a11yItemName`, `a11yAnnouncementConfig`, `handleVisualClass` |
| `sortableItem` | `model: T` (required), `groupName`, `disabled`, `isDraggingDisabled`, `handle`, `distance`, `spacing`, `onDragStart`, `onDragStop` |
| `sortableHandle` | none. Sets `data-sortable-handle`, `tabindex="0"`, `role="button"` |

### Use `Reorder`, don't wire the modifiers again

`app/components/reorder.gts` is the only file that applies the modifiers. It is generic over `T` and yields each item and its index:

```gts
<div
  class="tw:flex tw:flex-col"
  {{sortableGroup groupName=this.id onChange=@onChange}}
  ...attributes
>
  {{#each @value as |item index|}}
    <div class="tw:flex tw:items-center tw:gap-2 tw:mb-2!" {{sortableItem groupName=this.id model=item}}>
      <div {{sortableHandle}}>…number, or grip icon on hover…</div>
      <div class="tw:grow tw:min-w-0">{{yield item index}}</div>
      <Button @label={{t "buttons.delete"}} @icon={{faTrash}} @isIconOnly={{true}} @color="danger" {{on "click" (fn @onDelete item)}} />
    </div>
  {{/each}}
</div>
```

`Reorder` args: `@value: T[]`, `@onChange: (value: T[]) => void`, `@onDelete: (value: T) => void`. `groupName` comes from `guidFor(this)`, so two lists on one page don't interfere.

Callers:

| Caller | What it reorders |
|---|---|
| `app/components/form/reorder.gts` (`FormReorder`) | A `string[]` attribute with add/edit/delete. Used in `editors/affiliation.gts`, `editors/contract.gts`, and `editors/enrollment.gts` as `@onChange={{fn (mut @model.someArray)}}` |
| `app/components/multi-editors/enrollment-split.gts` | Enrollment split records |
| `app/templates/admin/marketing/knowledge-hub.gts` | Categories and videos, persisted through `planReorder` from `app/utils/ordering.ts` |

To persist an order to Firestore, copy `knowledge-hub.gts`. Its `onChange` handler is an `@action` decorated with `@notify(tKey('models.<model>.actions.save.success'), tKey('…save.error'), { skipSuccess: true })`. It builds a plan with `planReorder(...)` and saves each changed record's `order` field. `app/utils/ordering.ts` uses sparse `order` values (`ORDER_STEP` apart) and sorts client-side with `byOrder`. Don't `orderBy('order')` in Firestore: combined with a filter it needs a composite index, and it silently drops documents that lack the field.

### Testing

```ts
import { drag } from 'ember-sortable/test-support';

await drag('mouse', '[data-sortable-handle]', () => ({ dx: 0, dy: 30 }));
assert.dom().includesText('1 B 2 A 3 C');
```

See `tests/integration/components/reorder-test.gts`. `ember-sortable/test-support` also exports `reorder(mode, itemSelector, ...resultSelectors)` and the keyboard helpers (`isEnterKey`, `ARROW_KEY_CODES`, …).
