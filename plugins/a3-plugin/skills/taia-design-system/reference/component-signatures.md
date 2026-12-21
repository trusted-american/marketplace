# @trusted-american/ember — component signatures

Transcribed from the installed declarations, A3 `master` @ `ed51c4f2dd` (DS **0.0.10**):
`a3/node_modules/@trusted-american/ember/declarations/addon/**/*.d.ts`. If a version bump lands,
re-check there first — the `.d.ts` wins over this file, and Glint (`ember-tsc` in CI's Lint job)
fails the PR on any wrong arg. Read only the row you need.

**Legend.** **Bold** = required. Every component spreads `...attributes` onto its *Element*, so
`class="tw:…"`, `data-test-*`, `disabled=`, `placeholder=` go straight on it.

- **Link args** (all optional; any of them turns the element into a link): `@route @model @query @href @isLocalHref`
- **Form args** (every `Form*` field except Dropzone/Label/Help/Feedback/`*Input` sub-parts):
  **`@label`** **`@id`** **`@requiredLabel`** `@isRequired @help @validLabel @invalidLabel @isInputOnly @size @errors`
  (`@errors: { message: string }[]`, `@size: Size`). A3 always passes `@requiredLabel={{t "buttons.required"}}`.
- `Color` = `'primary'|'secondary'|'success'|'danger'|'warning'|'info'|'upsell'`, `Size` = `'sm'|'lg'`
  (both `import type { Color, Size } from '@trusted-american/core'`). Icons are FontAwesome
  `IconDefinition` objects, never strings.

## Layout & navigation

| Component | Args | Blocks / yields | Element · test hook |
|---|---|---|---|
| `Frame` | — | default | div |
| `Main` | — | default yields `{ topHeader, body, footer }` | main · `data-test-main` |
| `MainTopHeader` / `MainHeader` / `MainFooter` | — | default | HTMLElement · `data-test-main-top-header` / `-header` / `-footer` |
| `MainBody` | `@isCentered` | default | HTMLElement · `data-test-main-body` |
| `Aside` | **`@title @logo @route @isCollapsed @collapseLabel @onChange(isCollapsed)`** | `<:header>`, `<:default>` yields `{ item, group, title }`, `<:footerNav>` yields `{ item }`, `<:footer>` | · `data-test-aside` |
| `AsideGroup` | **`@label @route`** `@icon` | default | a |
| `AsideItem` | Link args, **`@label`** `@icon @count @trailingIcon @isDisabled` | default | a |
| `AsideTitle` | **`@label`** | — | div |
| `Nav` | `@isPills @isFill @isVertical @isStatic` | default yields `{ item }` | HTMLElement · `data-test-nav` |
| `NavItem` | Link args, `@label @icon @count @trailingIcon @isDisabled` | default | a · `data-test-nav-item` |
| `BreadcrumbTrail` | — (renders ember-breadcrumb-trail) | — | · `data-test-breadcrumb-trail`, `-item` |
| `Link` / `AlertLink` | Link args, `@label @icon @isIconTrailing @isIconOnly` | default | a · `data-test-link` / `data-test-alert-link` |
| `Pagination` | **`@nextButtonLabel @previousButtonLabel @viewingLabel @ofLabel @resultsLabel`** + either offset mode **`@page @pageSize @totalItems @onChange(page)`** or cursor mode **`@canNext @canPrevious @onNext @onPrevious`** | — | div · `data-test-pagination`, `data-test-previous`, `data-test-next` |

## Actions

| Component | Args | Blocks / yields | Element · test hook |
|---|---|---|---|
| `Button` | Link args, **`@label`** `@type` (default `"button"`; `"submit"` in forms) `@icon @isIconTrailing @isIconOnly @size @isOutline @isFullWidth @color` (default secondary) `@isLoading @count @isLabel @shortcut @isDisabled` | default (only rendered in `@isLabel` mode) | button / a / label · `data-test-button` |
| `ButtonGroup` | `@size` | default yields `{ button }` | div · `data-test-button-group` |
| `ButtonSet` | — | default yields `{ button }` | div · `data-test-button-set` |
| `CloseButton` | **`@label`** | — | button · `data-test-close-button` |
| `Copy` | **`@value`** `@container @delegateClickEvent @onSuccess @onError @isButton @isFullWidth` | default | button · `data-test-copy` |
| `CopyBox` | **`@value`** | — | div · `data-test-copy-box` |
| `Dropdown` | — (the `.dropdown-menu`; the trigger is a sibling with `{{dropdown}}`) | default yields `{ item, divider }` | div · `data-test-dropdown` |
| `DropdownItem` | Link args, `@color @label @subtitle @icon @isIconHidden @shortcut @isDisabled` | default | HTMLElement · `data-test-dropdown-item` |
| `DropdownHeader` | **`@label`** | — | h6 |
| `DropdownDivider` | — | — | hr · `data-test-dropdown-divider` |

`Button` notes: the label is `@label`, not block content. `@isLoading` disables the `<button>` and shows a
spinner. `@isDisabled` only affects the link form (`@route`/`@href`); on a real `<button>` A3 passes the
HTML attribute instead — `disabled={{@model.isSaving}}` (see `app/components/editor-toolbar.gts`).

## Display & feedback

| Component | Args | Blocks / yields | Element · test hook |
|---|---|---|---|
| `Alert` | `@color @icon`; closeable only with both **`@closeButtonLabel @onClose`** | `<:title>`, `<:default>` yields `{ link }` | div · `data-test-alert` |
| `Avatar` | **`@id`** (seeds the identicon) **`@alt`** `@url @size` (number) | — | img · `data-test-avatar` |
| `Badge` | `@label @color @icon @isPill @isLoading` — **no block** | — | HTMLElement · `data-test-badge` |
| `Banner` | `@color` | default | HTMLElement · `data-test-banner` |
| `FileType` | **`@name`** (file name; type is inferred) `@size` (FA `SizeProp`) | — | div · `data-test-file-type` |
| `Heading` | **`@title`** `@subtitle @type` (eyebrow) `@identifier` (monospace, right) | default (rendered beside the title — put page actions here) | div · `data-test-heading` |
| `Subheading` | **`@title`** | default | HTMLElement · `data-test-subheading` |
| `Icon` | **`@icon`** `@color @isFixedWidth @size` (FA `SizeProp`) `@transform` | — | svg · `data-test-icon` |
| `Placeholder` | **`@icon @title`** `@subtitle`; one button: **`@buttonLabel @onClick`**; two: also **`@secondaryButtonLabel @onSecondaryClick`** | — | HTMLElement · `data-test-placeholder`, `data-test-title`, `data-test-subtitle` |
| `Progress` | — | default yields `{ bar }` | · `data-test-progress` |
| `ProgressBar` | **`@value`** `@color @isLabeled @isStriped @isAnimated` | — | div · `data-test-progress-bar` |
| `Ratio` | `@ratio` (`'1x1'|'4x3'|'16x9'|'21x9'`) | default | div · `data-test-ratio` |
| `Skeleton` | — (size it with `class`) | — | · `data-test-skeleton` |
| `Spinner` | **`@loadingLabel`** `@color` (Color or `'white'`) `@isLarge` | — | div · `data-test-spinner` |
| `StatCard` | Link args, **`@label`** `@value @icon` | default | div · `data-test-stat-card` |
| `Toast` | **`@closeButtonLabel`** `@color @onClose` | `<:title>`, `<:body>`, `<:buttons>` | · `data-test-toast` |
| `ToastContainer` | — | default | div · `data-test-toast-container` |
| `Calendar` | **`@events`** (`{ id?, title, start: Date, backgroundColor? }[]`) `@onSelect(event, info)` | — | div · `data-test-calendar` |

## Containers & overlays

| Component | Args | Blocks / yields | Element · test hook |
|---|---|---|---|
| `Card` | — | default yields `{ header, body, footer }` | div · `data-test-card` |
| `CardHeader` / `CardBody` / `CardFooter` | — | default | div |
| `Accordion` | `@isFlush @isAlwaysOpen` | default yields `{ item }` (accordion pre-bound) | div · `data-test-accordion` |
| `AccordionItem` | `@isOpen` | default yields `{ button, body }` | div |
| `AccordionButton` / `AccordionBody` | (`button`: `@isOpen`) | default | button / div |
| `Collapse` | `@isHorizontal` | default | div · `data-test-collapse` — give it an `id` and toggle it with `{{collapse "that-id"}}` |
| `Modal` | **`@title @closeButtonLabel @onClose`** `@size` (`'sm'|'lg'|'xl'`) `@isStatic @isKeyboard @isFocus @isFullscreen @hideClose` | `<:default>` and `<:footer>` each yield `close()` | div · `data-test-modal` |
| `Flyout` | **`@title @closeButtonLabel @onClose`** | `<:default>`, `<:footer>` | div · `data-test-flyout` |
| `ListGroup` | `@isFlush @isNumbered @isHorizontal @color` | default yields `{ item }` | ul · `data-test-list-group` |
| `ListGroupItem` | Link args, `@isAction` | default | a / li |

`Modal` and `Flyout` have **no `@isOpen`**: they open when inserted and call `@onClose` once hidden.
Mount them inside `{{#if this.isOpen}}` and clear the flag in `@onClose`.

## Data

| Component | Args | Blocks / yields | Element · test hook |
|---|---|---|---|
| `Table<T>` | **`@data`** + **`@nextButtonLabel @previousButtonLabel @viewingLabel @ofLabel @resultsLabel`**; `@isSortable @pagination` (`'local'|'cursor'|'offset'`) `@canNext @canPrevious @page @totalItems @onNext @onPrevious @onChangePage` | default yields `{ header, body, footer, tfoot, paginationData, actions }` (ember-yeti-table: `header` yields `column` with `@prop @sortable @sort @visible`; `body` yields `row` and each record; `row` yields `cell`) | div · `data-test-table` |
| `BasicTable` | `@isSmall @isBordered` | default (write `<thead>/<tbody>` yourself) | table · `data-test-basic-table` |
| `PropertyList` | **`@noLabel @copyLabel @copiedLabel`** `@title @isHorizontal` | default yields `{ item }` (labels pre-bound) | div · `data-test-property-list` |
| `PropertyListItem` | **`@value @label`** `@help @isStatic` (+ the three labels when used standalone) | `<:default>` (custom value), `<:trailing>` | HTMLElement |
| `ListFilter<T>` | **`@predicates @label @onChange(key, value)`** + required labels **`@clearLabel @doneLabel @modeLabel @inTheLastLabel @equalsLabel @betweenLabel @isAfterLabel @isAfterOrOnLabel @isBeforeLabel @isBeforeOrOnLabel @valueLabel @valueALabel @valueBLabel @andLabel @daysLabel @monthsLabel @requiredLabel @chooseLabel @searchLabel`**; optional `@loadingLabel @noResultsLabel @typeToSearchLabel` | — | · `data-test-list-filter` (+ `-dropdown`, `-option`, `data-test-clear`, `data-test-done`, `data-test-predicate-toggle`, `data-test-predicate-value`, `data-test-mode`) |
| `ListSort<T>` | **`@sortBy @sortAscending @options @label @highToLowLabel @lowToHighLabel @onChange(sortBy, sortAscending)`** | — | · `data-test-list-sort` (+ `-dropdown`, `data-test-sort-by`, `data-test-sort-ascending-true/false`) |
| `ListAttributes<T>` | **`@presets @options @selected @label @onChange(selected)`** | — | · `data-test-preset`, `data-test-option` |

`Predicate<T>` (`components/list-filter`) is a union: `{ type?: 'single', options, value, isClearable? }`,
`{ type: 'multi', options, value: T[], isSearchable? }`, `{ type: 'search', search(query), value, valueLabel?, … }`,
`{ type: 'search', isMultiple: true, search, value: T[], valueOptions? }`, `{ type: 'string', value }`,
`{ type: 'date', value: DateRangeQueryParam }` — each also has **`label`** and **`key`**. In A3 you rarely
render `ListFilter`/`ListSort`/`ListAttributes` directly: `app/components/list-toolbar.gts` wraps all three
with the labels filled in.

## Forms

All take **Form args** (above) unless noted. `@onChange` receives the *value*, not the event.

| Component | Value args | Extras | Element · test hook |
|---|---|---|---|
| `FormInput` | **`@value`** (`string \| null \| undefined`) **`@onChange(string)`** `@type` | blocks: `<:default>` (input-group prefix), `<:actions>` (appended) | input · `data-test-form-input` |
| `FormTextarea` | **`@value @onChange(string)`** | — | textarea · `data-test-form-textarea` |
| `FormNumberInput` | **`@value`** (`number \| null`) **`@onChange(number \| null)`** `@type` (`'number'|'range'`) | — | input · `data-test-form-number-input` |
| `FormPhoneInput` | **`@value @onChange(string \| null)`** | — | input · `data-test-form-phone-input` |
| `FormDateInput` | **`@value`** (`Date \| null`) **`@onChange(Date \| null)`** `@type` (`'date'|'month'`) `@min @max @isLocalTimeZone` | — | input |
| `FormTimeInput` | **`@value`** (`Date \| null`) **`@onChange(Date \| null)`** | — | input · `data-test-form-time-input` |
| `FormCheck` | **`@value`** (`boolean \| null`) **`@onChange(boolean)`** `@isInline @isSwitch` | — | input · `data-test-form-check` |
| `FormSelect<T>` | **`@options`** (`T`, `{ value, label }` or `{ groupLabel, options }`) **`@selected @onChange(T)`** `@chooseLabel` | `T` is a primitive | select · `data-test-form-select` |
| `FormRadio<T>` | **`@options`** (`{ value, label, help? }[]`) **`@selected @onChange(T)`** `@isInline` | — | input |
| `FormRadioButton<T>` | **`@options`** (`{ value, label, color? }[]`) **`@selected @onChange(T)`** | — | div |
| `FormRadioCard<T>` | **`@options`** (`{ value, label, help?, imgUrl?, icon? }[]`) **`@selected @onChange(T)`** | — | div |
| `FormPowerSelect<T>` | **`@selected @chooseLabel @searchLabel @onChange(T)`**; `@options` or `@search(query)`; `@searchField @matcher @isClearable @isDisabled @verticalPosition @loadingLabel @noResultsLabel @typeToSearchLabel @onCreate(query)` | default block yields each option | HTMLElement · `data-test-form-power-select` |
| `FormPowerSelectMultiple<T>` | **`@selected`** (`T[]`) **`@chooseLabel @onChange(T[])`** — no `@searchLabel`; otherwise as above | default block yields each option | · `data-test-form-power-select-multiple` |
| `FormFileInput` | **`@onChange(file: File)`** | — | input · `data-test-form-file-input` |
| `FormFileDropzone` | *not* Form args: **`@titleLabel @subtitleLabel @activeTitleLabel @onCreate(file: File)`** `@accept @multiple` | — | · `data-test-form-file-dropzone` |
| `FormHtmlInput` (TipTap) | **`@value`** (`string \| null`) **`@onChange(string)`** + **`@editorLabel @codeLabel @boldButtonLabel @italicButtonLabel @strikeButtonLabel @headingButtonLabel @paragraphButtonLabel @quoteButtonLabel @numberedListButtonLabel @unorderedListButtonLabel @codeButtonLabel`** | — | · `data-test-editor`, `data-test-code` |
| `FormMarkdownInput` | **`@value @onChange(string)`** + **`@writeLabel @previewLabel @headingLabel @boldLabel @italicLabel @codeLabel @linkLabel @numberedListLabel @unorderedListLabel`** | — | textarea · `data-test-write`, `data-test-preview` |
| `FormLabel` | *not* Form args: **`@label @for @requiredLabel`** `@isRequired @isCheck` | — | label · `data-test-form-label` |
| `FormHelp` | **`@label`** | — | div · `data-test-form-help` |
| `FormFeedback` | **`@validLabel @invalidLabel`** (both may be `undefined`) | — | div · `data-test-form-feedback` |
| `FormCheckInput` | **`@value @label @id @onChange(boolean)`** `@isRequired @isInputOnly` (bare checkbox) | — | input |
| `FormRadioInput` | **`@checked @name @id`** `@isRequired` (bare radio) | — | input |

Types for forms: `import type { Option } from '@trusted-american/ember/components/form/select'`,
`import type { Group } from '@trusted-american/ember/components/form/power-select'`,
`import type { FormInputArgs } from '@trusted-american/ember/components/form/input'`.

## Helpers, modifiers, utils

All are **default exports** of their module and **named exports of the barrel**:
`import { timestamp, fromNow, fileSize, theme, tooltip, dropdown, collapse } from '@trusted-american/ember'`.

| Name | Signature | Real A3 invocation |
|---|---|---|
| `timestamp` helper | `(date, { utc?, format?: 'date'\|'time'\|'numberDate'\|'year'\|'full' })` | `{{timestamp @model.effectiveAt utc=true format="numberDate"}}`, `{{timestamp @model.createdAt}}` |
| `fromNow` helper | `(date, { isCompact? })` | `{{fromNow client.createdAt}}` |
| `fileSize` helper | `(bytes: number)` | `{{fileSize file.size}}` |
| `theme` helper | `(theme: 'light' \| 'dark')` → sets the Bootstrap theme | `{{theme this.theme}}` (`import type { Theme } from '@trusted-american/ember/helpers/theme'`) |
| `tooltip` modifier | positional **title** + named Bootstrap `Tooltip.Options` + `onShow/onShown/onHide/onHidden` | `{{tooltip (t "components.accessDenied.subtitle")}}`, `{{tooltip (t "routes.tma.expandMenu") trigger="hover"}}` |
| `dropdown` modifier | no positional; named Bootstrap `Dropdown.Options` + callbacks; put it on the trigger right before `<Dropdown>` | `{{dropdown}}`, `{{dropdown autoClose="outside"}}` |
| `collapse` modifier | optional positional target **id** (no `#`) | `<button {{collapse "filters"}}>` + `<Collapse id="filters">` |
| `checkValidity` util | method decorator: `preventDefault()`s the submit event and only calls the method when `form.checkValidity()` passes (else adds `was-validated`) | `import checkValidity from '@trusted-american/ember/utils/check-validity'` — used by `app/components/form.gts` |
| `fileType` util | `(name: string) => 'image'\|'audio'\|'pdf'\|'csv'\|'zip'\|'word'\|'excel'\|'outlook'\|null` | `import fileType from '@trusted-american/ember/utils/file-type'` |
| `isValidDate` util | `(value: unknown) => boolean` | `import isValidDate from '@trusted-american/ember/utils/is-valid-date'` |

## Tokens (CSS)

From `addon/styles/design-system.css` (`:root`) — these are **Bootstrap variables the DS overrides or adds**;
there are no `--ds-*` variables:

| Variable | Value |
|---|---|
| `--bs-border-radius` | `0.5rem` |
| `--bs-disabled` | `#adb5bd` |
| `--bs-upsell` | `var(--bs-purple)` |
| `--bs-upsell-text-emphasis` / `--bs-upsell-bg-subtle` / `--bs-upsell-border-subtle` | `#2c1a4d` / `#e2d9f3` / `#c5b3e6` |

Matching utility classes: `.text-disabled`, `.bg-disabled`, `.text-bg-disabled`, `.text-upsell`, `.bg-upsell`,
`.text-bg-upsell`, `.alert-upsell`, `.btn-upsell`. A3 uses `text-disabled` for "no value" text
(`app/components/maybe-empty.gts`, `app/components/empty.gts`).

## Real A3 usage to copy

```gts
// app/components/editors/carrier-fact.gts — a form field
<FormInput
  @value={{@model.question}}
  @label={{t "models.carrierFact.attrs.question"}}
  @id="question"
  @isRequired={{true}}
  @requiredLabel={{t "buttons.required"}}
  @onChange={{fn (mut @model.question)}}
  data-test-question
/>

// app/components/editors/carrier-product.gts — a belongsTo picker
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
  {{carrier.name}}
</FormPowerSelect>

// condensed from app/components/actions-button.gts + app/components/dropdowns/carrier-file.gts
// (there `@onEdit`/`@onDelete` are optional, so the real file guards them with `(if @onEdit … noop)`)
<Button @label={{t "buttons.actions"}} @icon={{faAngleDown}} @isIconTrailing={{true}} @color="primary" {{dropdown}} />
<Dropdown as |dropdown|>
  <dropdown.item @label={{t "buttons.edit"}} data-test-edit {{on "click" (fn @onEdit @model)}} />
  <dropdown.divider />
  <dropdown.item @label={{t "buttons.delete"}} @color="danger" data-test-delete {{on "click" (fn @onDelete @model)}} />
</Dropdown>

// app/components/modals/google-review.gts — modal mounted by a condition
{{#if this.currentUser.user.preference.promptReview}}
  <Modal
    @title={{t "components.modals.googleReview.title"}}
    @closeButtonLabel={{t "buttons.close"}}
    @onClose={{this.rejectReview}}
  >
    <:default>{{t "components.modals.googleReview.body" title=(t "app.name")}}</:default>
    <:footer>
      <Button @label={{t "components.modals.googleReview.title"}} @color="primary" @href={{t "business.reviewURL"}} />
    </:footer>
  </Modal>
{{/if}}

// app/components/viewers/mailer-order.gts — key/value view
<PropertyList @noLabel={{t "no"}} @copyLabel={{t "buttons.copy"}} @copiedLabel={{t "buttons.copied"}} as |list|>
  <list.item @value={{@model.locations}} @label={{t "models.mailerOrder.attrs.locations.label"}} />
</PropertyList>
```

For a full `Table` with cursor pagination copy `app/components/lists/brand.gts` (extends `./-list`).
