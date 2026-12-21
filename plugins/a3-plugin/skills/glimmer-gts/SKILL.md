---
name: glimmer-gts
description: Glimmer component and strict-mode GTS reference for A3 — exported Signatures, class vs template-only (TOC) components, arrow-function handlers, @trusted-american/ember components, tw: classes, t for strings, and real A3 component patterns
version: 0.2.0
---

# Glimmer Components & GTS in A3

Every component and route template in A3 is a strict-mode `.gts` file: everything used in
`<template>` is imported. Before writing a new component, open one sibling in the same
`app/components/<folder>/` — folders `badges`, `dropdowns`, `editors`, `lists`, `panes`,
`search-lists`, and `viewers` each have a `README.md` describing their role.

## Class Component

```gts
// app/components/banners/impersonation.gts
import { on } from '@ember/modifier';
import { faXmark } from '@fortawesome/free-solid-svg-icons';
import Component from '@glimmer/component';
import { Banner, Icon } from '@trusted-american/ember';
import { t } from 'ember-intl';
import localStorage from 'ember-local-storage-decorator';

export interface BannersImpersonationSignature {
  Args: {
    onClick: () => void;
  };
}

export default class BannersImpersonation extends Component<BannersImpersonationSignature> {
  @localStorage formerToken: string | null = null;

  click = (event: Event) => {
    event.preventDefault();
    this.args.onClick();
  };

  <template>
    {{#if this.formerToken}}
      <Banner @color="upsell" class="tw:relative tw:z-1056" data-test-banners-impersonation>
        <a href="#" class="text-reset" data-test-deimpersonate {{on "click" this.click}}>
          <Icon @icon={{faXmark}} @isFixedWidth={{true}} />
          {{t "components.banners.impersonation.message"}}
        </a>
      </Banner>
    {{/if}}
  </template>
}
```

Conventions this shows:
- **Export the Signature** as `<ClassName>Signature` (callers and tests import it).
- **Class name** = path in PascalCase (`banners/impersonation` → `BannersImpersonation`).
- **Handlers are arrow-function fields** (`click = () => {}`) — ~2:1 over `@action` in A3.
  Use `@action` only on a method that carries another decorator, e.g.
  `@action @notify(tKey('…success'), tKey('…error')) async save() {}` (see `a3/utils/form-decorators`).
- **No bare strings** — every visible string goes through `{{t "…"}}` (template-lint
  `no-bare-strings` fails CI). Keys live in `translations/components/en-us.yml` etc.
- **`data-test-*`** attributes on anything a test will target.
- **Styling** — `tw:` Tailwind utilities for layout; DS components for UI. See
  `tailwind-bootstrap`.

## Template-only Component (TOC)

```gts
// app/components/badges/ticket-status.gts
import type { TOC } from '@ember/component/template-only';
import { Badge } from '@trusted-american/ember';
import type TicketModel from 'a3/models/ticket';
import { t } from 'ember-intl';
import { eq } from 'ember-truth-helpers';

export interface BadgesTicketStatusSignature {
  Args: {
    status: TicketModel['status'];
  };
}

const BadgesTicketStatus: TOC<BadgesTicketStatusSignature> = <template>
  {{#if (eq "open" @status)}}
    <Badge @label={{t "models.ticket.attrs.status.opts.open"}} @color="success" />
  {{else if (eq "closed" @status)}}
    <Badge @label={{t "models.ticket.attrs.status.opts.closed"}} @color="danger" />
  {{/if}}
</template>;

export default BadgesTicketStatus;
```

Components use `const X: TOC<Sig> = <template>…</template>; export default X;`. Route
templates use the anonymous form `<template>…</template> satisfies TOC<XSignature>;` (see
`templates/route-template.md`).

## Signatures

```ts
export interface ListsFooSignature {
  Args: {
    model: FooModel[];          // required
    isAdmin?: boolean;          // optional
    onView: (foo: FooModel) => void;
  };
  Blocks: {
    default: [foo: FooModel];   // positional yield params
    actions: [];                // named block → <:actions>
  };
  Element: HTMLDivElement;      // element that receives ...attributes
}
```

Omit `Blocks`/`Element` when the component yields nothing / has no `...attributes`. Yielded
components are typed with `WithBoundArgs<typeof Step, 'stepManager'>` from
`@glint/template` (see `app/components/wizard.gts`).

## Strict-mode Imports

| Need | Import |
|------|--------|
| `fn`, `hash`, `array`, `concat`, `get` | `@ember/helper` |
| `on` | `@ember/modifier` |
| `LinkTo` | `@ember/routing` |
| `t`, `tKey`, `type IntlService as Intl` | `ember-intl` |
| `eq`, `not`, `and`, `or`, `gt`, `lte`, … | `ember-truth-helpers` |
| `can` / `cannot` (default exports) | `ember-can/helpers/can`, `ember-can/helpers/cannot` |
| DS components/helpers/modifiers | `import { Button, Icon, Modal, tooltip } from '@trusted-american/ember'` |
| Icons | `import { faUser } from '@fortawesome/free-solid-svg-icons'` → `<Icon @icon={{faUser}} />` |
| `pageTitle` / `breadcrumb` | `ember-page-title` / `ember-breadcrumb-trail` |
| `trustHTML` | `@ember/template` (never `htmlSafe` from `@ember/string`) |
| App components | `import ListsAgency from 'a3/components/lists/agency'` |

Local functions in the module work as helpers in the template:
`const subtract = (a: number, b: number) => a - b;` (see `app/components/star-rating.gts`).

## Template Syntax Essentials

```gts
{{#if (can "read enrollment")}} … {{else}} … {{/if}}
{{#each @model as |client index|}} … {{else}} <Empty … /> {{/each}}
<Button @label={{t "buttons.save"}} @color="primary" {{on "click" (fn this.select @client)}} />
<Modal @title={{t "…"}} @closeButtonLabel={{t "buttons.close"}} @onClose={{@onClose}}>
  <:default>…</:default>
  <:footer>…</:footer>
</Modal>
```

- Pass functions by reference (`{{on "click" this.save}}`); use `fn` only to pre-bind args.
- `(fn (mut @model.name))` is the A3 idiom for a DS input's `@onChange` setter — it takes the
  new value as its only argument. Never write `(fn (mut x) value="target.value")`.

## Patterns to Copy

| Need | Copy |
|------|------|
| Model form fields | `app/components/editors/brand.gts` — extends `Editor<T>` from `./-editor`, `FormInput @onChange={{fn (mut @model.name)}}` with `@label`/`@id`/`@requiredLabel` |
| Form submit with validation | `app/components/form.gts` (`@action @checkValidity submit`) |
| Edit/delete modal | `app/components/modals/editor.gts` (`ModalsEditor` with `@onSave/@onDelete/@onCancel`) |
| Save with notify | `app/components/client-status-progress.gts` |
| Paginated table | `app/components/lists/agency.gts` (extends `List` from `./-list`; DS `Table` with `@onNext/@onPrevious`) |
| Empty / error states | `app/components/empty.gts`, `app/components/error.gts` (DS `Placeholder`) |
| Loading | `<Spinner @loadingLabel={{t "loading"}} />`; async relationship → `<Await>` from `@warp-drive/ember` |
| Modal without editor | `app/components/modals/impersonate.gts` |
| TMA | `app/components/tma/` |

## Never in New Code

- Raw Bootstrap markup for things the DS covers (`btn`, `form-control`, `modal`, `card`,
  `spinner-border`, `badge`) — use `Button`, `FormInput`, `Modal`, `Card`, `Spinner`, `Badge`
- `FaIcon` / `@fortawesome/ember-fontawesome` (not installed) or string icon names
- Unprefixed Tailwind (`flex`, `gap-2`) — it is `tw:flex`, `tw:gap-2`
- `import { can } from 'ember-can'`, `htmlSafe` from `@ember/string`, `hbs` templates,
  classic components, `{{action}}`, `this.set`
- Hardcoded user-visible strings

## Further Investigation

- Design system signatures: `taia-design-system` skill, or
  `node_modules/@trusted-american/ember/declarations/addon/components/**`
- Glint typing: `glint-type-checking`; helpers: `ember-helpers`
- Ember Guides (pin to 6.9): Components → Template Tag Format
