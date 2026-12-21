---
name: taia-design-system
description: TAIA design system (@trusted-american/ember) as A3 uses it — barrel imports, real component args (required @label/@id/@requiredLabel, @isLoading, IconDefinition icons, Modal without @isOpen), A3 wrappers (Empty, Error, Form + checkValidity, FormPowerSelectAsync, EditorToolbar, ListToolbar), <Await> loading/error states, tw:-prefixed Tailwind vs Bootstrap classes, --bs-* tokens, helpers, modifiers, and built-in data-test hooks
version: 0.2.0
---

# TAIA Design System in A3

> Exact args for every component, helper, modifier and util live in
> `reference/component-signatures.md`. Read only the row you need.

## Source of truth

1. **Installed declarations** (what Glint checks against in CI):
   `a3/node_modules/@trusted-american/ember/declarations/addon/` — `index.d.ts` is the barrel,
   `components/**/*.d.ts` the signatures. Component sources (`.gts`) are in `…/ember/addon/components/`,
   CSS in `…/ember/addon/styles/`. A3 pins `@trusted-american/ember` `^0.0.10` and `@trusted-american/core`
   `^0.0.8` (types `Color`, `Size`).
2. **DS repo** (read-only): `~/Desktop/TAIA/design-system` — `packages/ember/addon/`, docs app in
   `packages/ember/tests/dummy/`. Published docs: https://taia-design-system.netlify.app
3. **A3 call sites** — `grep -rn "<FormPowerSelect" app/components/editors` beats any doc.

## Imports

Components, helpers and modifiers come from the **barrel**, as named imports:

```ts
import { Button, FormInput, Icon, Modal, timestamp, tooltip } from '@trusted-american/ember';
```

Deep paths are only for types and utils — these are the ones A3 uses:

```ts
import type { Option } from '@trusted-american/ember/components/form/select';
import type { Group } from '@trusted-american/ember/components/form/power-select';
import type { FormInputArgs } from '@trusted-american/ember/components/form/input';
import type { ListAttributesKey } from '@trusted-american/ember/components/list-attributes';
import type { Predicate, FilterOption } from '@trusted-american/ember/components/list-filter';
import type { Theme } from '@trusted-american/ember/helpers/theme';
import checkValidity from '@trusted-american/ember/utils/check-validity';
import fileType from '@trusted-american/ember/utils/file-type';
import isValidDate from '@trusted-american/ember/utils/is-valid-date';
import type { Color, Size } from '@trusted-american/core';
```

Templates are strict-mode `.gts`: use the PascalCase import (`<FormInput>`, `<CardBody>`) or the
yielded sub-component (`<Card as |card|><card.body>`, `<Dropdown as |dropdown|><dropdown.item>`).
`<Form::Input>`, `<Nav::Item>` and `<Main::Body>` do not resolve.

## Rules the signatures impose

- **Every user-facing string is an arg, and every one goes through `t`** (template-lint `no-bare-strings`
  is on): `@label`, `@title`, `@loadingLabel`, `@closeButtonLabel`, `@chooseLabel`, … are required.
- **Form fields** need `@label`, `@id`, `@requiredLabel={{t "buttons.required"}}`; `@isRequired`, not
  `@required`; errors are `@errors` (`{ message }[]`); `@onChange` receives the value. Selects use
  `@selected`, checkboxes use `@value`.
- **Booleans are `@is*`**: `@isLoading`, `@isOutline`, `@isDisabled`, `@isIconOnly`, `@isPill`, `@isFlush`.
- **Button** has no block content — `@label` (plus `@isIconOnly` for icon buttons). Use the HTML
  `disabled=` attribute on a `<button>`; `@isDisabled` only affects the link form.
- **Icons are objects**: `import { faTrash } from '@fortawesome/free-solid-svg-icons'` then
  `@icon={{faTrash}}` / `<Icon @icon={{faTrash}} />`. No `FaIcon`, no string names.
- **Modal and Flyout have no `@isOpen`** — render them inside `{{#if}}`; they open on insert and call
  `@onClose` when hidden. Their blocks yield a `close` function.
- **Badge has no block** (`@label`); **Placeholder** is `@icon @title @subtitle` (+ `@buttonLabel @onClick`).

## Component index

| Need | Components |
|---|---|
| Page shell | `Frame`, `Main` (+ `MainTopHeader`, `MainHeader`, `MainBody`, `MainFooter`), `Aside` (+ `AsideGroup`, `AsideItem`, `AsideTitle`), `Heading`, `Subheading`, `BreadcrumbTrail` |
| Navigation | `Nav` + `NavItem`, `Link`, `Pagination` |
| Actions | `Button`, `ButtonGroup`, `ButtonSet`, `CloseButton`, `Copy`, `CopyBox`, `Dropdown` (+ `DropdownItem`, `DropdownHeader`, `DropdownDivider`) |
| Display | `Badge`, `Icon`, `Avatar`, `FileType`, `StatCard`, `PropertyList` + `PropertyListItem`, `ListGroup` + `ListGroupItem`, `Calendar` |
| Feedback | `Alert` (+ `AlertLink`), `Banner`, `Toast`, `ToastContainer`, `Spinner`, `Skeleton`, `Placeholder`, `Progress` + `ProgressBar` |
| Containers | `Card` (+ `CardHeader`, `CardBody`, `CardFooter`), `Accordion` (+ `AccordionItem`, `AccordionButton`, `AccordionBody`), `Collapse`, `Modal`, `Flyout`, `Ratio` |
| Data | `Table` (ember-yeti-table), `BasicTable`, `ListFilter`, `ListSort`, `ListAttributes` |
| Forms | `FormInput`, `FormTextarea`, `FormNumberInput`, `FormPhoneInput`, `FormDateInput`, `FormTimeInput`, `FormCheck`, `FormSelect`, `FormRadio`, `FormRadioButton`, `FormRadioCard`, `FormPowerSelect`, `FormPowerSelectMultiple`, `FormFileInput`, `FormFileDropzone`, `FormHtmlInput`, `FormMarkdownInput`, `FormLabel`, `FormHelp`, `FormFeedback`, `FormCheckInput`, `FormRadioInput` |
| Helpers | `timestamp`, `fromNow`, `fileSize`, `theme` |
| Modifiers | `tooltip`, `dropdown`, `collapse` |

## A3 wrappers — use these before the raw DS component

| Wrapper | What it adds |
|---|---|
| `a3/components/empty` | Empty state: `<Empty @icon={{faX}} @model={{t "models.x.plural"}} />` renders a `Placeholder`; `@isCompact={{true}}` renders muted inline text |
| `a3/components/error` | Error state: `<Error @error={{error}} />` (Placeholder) or `@isCompact={{true}}` (red inline text + tooltip). The import shadows the global `Error` — that is the convention |
| `a3/components/form` | `<Form @model={{m}} @onSave={{fn}}>` — a `novalidate` form whose submit is `@action @checkValidity`, then `model.validate()`, then `@onSave(model, event)` |
| `a3/components/editor-toolbar` | Save/cancel/delete `ButtonSet` + `FormErrors` for a `Form`; submit button is `@type="submit"` |
| `a3/components/form/power-select-async` | `FormPowerSelectAsync` — Algolia-backed search on `@modelName`, then loads the real record; fills `@chooseLabel`/`@searchLabel` (callers still pass Form args). Copy `app/components/editors/affiliation.gts` |
| `a3/components/list-toolbar` | Search + `ListFilter` + `ListSort` + `ListAttributes` with every label filled in |
| `a3/components/maybe-empty` | Renders the value or a muted em dash |
| `a3/components/actions-button` | The `{{dropdown}}` trigger that goes in front of a `dropdowns/*` menu |

## Loading, error, empty: `<Await>`

Promise-valued data (async relationships, `@query` functions) render through `Await` from
`@warp-drive/ember` — from `app/components/carrier-tree.gts`:

```gts
<Await @promise={{model.children}}>
  <:pending>
    <Spinner @loadingLabel={{t "loading"}} />
  </:pending>
  <:error as |error|>
    <Error @error={{error}} @isCompact={{true}} />
  </:error>
  <:success as |children|>
    {{#each children as |carrier|}}
      <CarrierTree @carrier={{carrier}} @isNode={{true}} />
    {{/each}}
  </:success>
</Await>
```

Lists use `Skeleton` rows for `:pending` and `Empty` when the resolved array is empty
(`app/components/card/list.gts`).

## Styling: `tw:` Tailwind next to Bootstrap

- `app/styles/app.css` imports only Tailwind's **theme and utilities** with `prefix(tw)` — no preflight;
  Bootstrap 5 (imported in `ember-cli-build.js`) supplies reboot and component CSS.
- Layout, spacing, sizing, flex/grid are Tailwind with the prefix: `tw:grid tw:gap-4`, `tw:col-span-6`,
  `tw:flex tw:items-center`. To beat a Bootstrap rule use the trailing important modifier: `tw:mb-0!`.
- Bootstrap classes that stay: theme-aware text/background (`text-secondary`, `text-body-secondary`,
  `bg-body-tertiary`), `small`, `visually-hidden`; DS utilities `text-disabled`, `text-upsell`.
- Never hand-write component markup (`btn`, `form-control`, `card-body`, `alert`, `spinner-border`) —
  A3 has effectively none; use the DS component.

## Tokens

`Color` = `primary | secondary | success | danger | warning | info | upsell`; `Size` = `sm | lg`.
CSS custom properties are Bootstrap's own (`--bs-*`), plus the DS additions `--bs-border-radius: 0.5rem`,
`--bs-disabled`, `--bs-upsell` (+ `-text-emphasis`, `-bg-subtle`, `-border-subtle`). There are no
`--ds-*` variables. Details in the reference file.

## Test hooks

Most DS components render a fixed hook: `data-test-button`, `data-test-heading`, `data-test-table`,
`data-test-placeholder`, `data-test-spinner`, `data-test-modal`, `data-test-alert`, `data-test-badge`,
`data-test-nav-item`, `data-test-form-input`, `data-test-form-power-select`, `data-test-list-filter`, …
(full list per component in the reference). Because they repeat, add your own `data-test-<name>` via
`...attributes` for anything a test must single out — on form fields it lands on the `<input>`.

## Related skills

`glimmer-gts` (component authoring), `tailwind-bootstrap`, `fontawesome`, `ember-power-select`,
`ember-intl`, `qunit-testing`.
