## 7. Template Syntax (GTS/GJS)

A3 templates are strict mode: every component, helper, and modifier below must be imported
(`Spinner`/`Placeholder` from `@trusted-american/ember`, `Error` from `a3/components/error`,
`t` from `ember-intl`, …). Snippets omit the imports for brevity. Visible text always goes
through `{{t}}` (template-lint `no-bare-strings`).

### 7.1 Conditionals

```gts
{{#if this.isLoading}}
  <Spinner @loadingLabel={{t "loading"}} />
{{else if this.error}}
  <Error @error={{this.error}} />
{{else if @model.length}}
  {{#each @model as |agency|}}<p>{{agency.name}}</p>{{/each}}
{{else}}
  <Placeholder @icon={{faBuilding}} @title={{t "components.empty.title" model=(t "models.agency.plural")}} />
{{/if}}

{{#unless @isCompact}} … {{/unless}}

{{! Inline conditionals }}
<div class={{if @isActive "tw:font-semibold" "tw:opacity-75"}}>…</div>
```

### 7.2 Iteration

```gts
{{#each @items as |item index|}}
  <div class="tw:flex tw:gap-2" data-test-item={{index}}>
    {{item.name}}
  </div>
{{else}}
  <Empty @isCompact={{true}} @model={{t "models.agency.plural"}} />
{{/each}}

{{! Iterating over object keys }}
{{#each-in @record as |key value|}}
  <dt>{{key}}</dt>
  <dd>{{value}}</dd>
{{/each-in}}
```

### 7.3 Yielding (Block Components)

```gts
{{! DS Card yields its parts }}
<Card as |card|>
  <card.header>{{t "…"}}</card.header>
  <card.body>…</card.body>
</Card>

{{! Yield a hash with a pre-bound component (app/components/wizard.gts) }}
{{yield (hash steps=this.steps Step=(component Step stepManager=this))}}
```

### 7.4 Named Blocks

```gts
{{! Definition }}
<template>
  <div ...attributes>
    {{yield}}
    {{#if (has-block "actions")}}
      <div class="tw:flex tw:gap-2">{{yield to="actions"}}</div>
    {{/if}}
  </div>
</template>

{{! Usage — DS Modal has default + footer blocks }}
<Modal @title={{t "buttons.signOut"}} @closeButtonLabel={{t "buttons.close"}} @onClose={{@onClose}}>
  <:default>{{t "components.modals.impersonate.deimpersonateError"}}</:default>
  <:footer>
    <Button @label={{t "buttons.signOut"}} @color="primary" {{on "click" this.reload}} />
  </:footer>
</Modal>
```

### 7.5 Splattributes

```gts
<template>
  <div class="tw:flex" ...attributes>
    {{! Invocation: <Foo class="tw:mb-4" data-test-foo /> }}
    {{! Result: <div class="tw:flex tw:mb-4" data-test-foo> }}
  </div>
</template>
```

### 7.6 Built-in Helpers and Keywords

Keywords (no import): `if`, `unless`, `each`, `each-in`, `let`, `yield`, `has-block`,
`has-block-params`, `in-element`, `component`, `helper`, `modifier`, `mut`, `outlet`.
Imported from `@ember/helper`: `fn`, `hash`, `array`, `concat`, `get` (and `uniqueId`, unused in A3).

```gts
{{concat "models." @modelName ".plural"}}        {{! string concatenation }}
{{fn this.select @client}}                       {{! partial application }}
{{fn (mut @model.name)}}                         {{! setter for a DS @onChange }}
{{hash name=(t "default") columns=this.columns}} {{! POJO }}
{{array "/assets/services/logo-designs.png"}}    {{! array }}
{{get modelIcons "agency"}}                      {{! dynamic property access }}
{{#in-element this.destination insertBefore=null}} … {{/in-element}}
```

### 7.7 ember-truth-helpers (v5, named imports)

```ts
import { and, eq, gt, gte, isArray, isEmpty, isEqual, lt, lte, not, notEq, or, xor } from 'ember-truth-helpers';
```

```gts
{{#if (eq "open" @status)}} … {{/if}}
{{#if (and @canEdit (not @isArchived))}} … {{/if}}
{{#if (notEq @model.status "closed")}} … {{/if}}
```

In strict mode the camelCase import name is what you call: `notEq`, `isEmpty` — not the
dasherized `not-eq` / `is-empty` loose-mode names.

---
