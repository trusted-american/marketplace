## @ember/helper

`import { array, concat, fn, get, hash } from '@ember/helper';`

### `fn` — partial application

Pre-binds arguments; call-time arguments are appended after them.

```gts
{{! excerpt from app/templates/admin/agencies/index.gts: clicking Edit sets controller.agency }}
@onEdit={{fn (mut @controller.agency)}}

{{! bind a loop value }}
{{#each @clients as |client|}}
  <Button @label={{client.name}} {{on "click" (fn this.select client)}} />
{{/each}}
```

- `(fn (mut x))` returns a one-argument setter. It is how A3 wires DS inputs:
  `<FormInput @value={{@model.name}} @onChange={{fn (mut @model.name)}} … />`
  (`app/components/editors/brand.gts`). `fn` has no named args — `value="target.value"` is
  invalid.
- No arguments to bind → pass the reference: `{{on "click" this.save}}`.
- Never invoke inside: `(fn (this.save))` calls `save` during render.

### `hash` — object literal

```gts
{{! app/templates/admin/agencies/index.gts }}
<EditorsExport
  @schemas={{array (hash name=(t "default") columns=@controller.schemas.default)}}
/>
<Nav as |nav|>
  <nav.item @query={{(hash)}} @label={{t "all"}} />
</Nav>
```

Values stay reactive. No spread support. Yielding a hash of pre-bound components:
`{{yield (hash steps=this.steps Step=(component Step stepManager=this))}}`
(`app/components/wizard.gts`).

### `array` — array literal

```gts
@images={{array "/assets/services/logo-designs.png"}}
@features={{(array)}}                                   {{! empty array }}
{{#if (includes @model.lostReason (array "do-not-call" "deceased"))}}  {{! includes = local fn }}
```

A new array each render — fine for small literals; use a getter for anything computed.

### `get` — dynamic key lookup

```gts
@icon={{get modelIcons "agency"}}                        {{! a3/utils/model-icons }}
{{t (get REASON_LABELS reason)}}                         {{! module-level lookup table }}
@canNext={{if @controller.endBefore true (get @model.agencies.meta "hasMore")}}
```

Use plain paths (`@model.name`) when the key is static.

### `concat` — string building

```gts
{{#if (can (concat "update " @modelName) @model)}}        {{! app/components/card/detail.gts }}
{{tooltip (concat (t "models.license.attrs.status.opts.expired") " " @date)}}
```

No separator is added. Don't build user-visible sentences with `concat` — use an ICU message
with arguments: `{{t "components.empty.title" model=(t "models.agency.plural")}}`.

### DOM ids

DS form inputs take a literal `@id` scoped by the form (`@id="name"` in
`app/components/editors/brand.gts`). When an id must be unique per instance, use
`guidFor(this)` from `@ember/object/internals` — the `Editor` base
(`app/components/editors/-editor.gts`) exposes `id = guidFor(this)`. `@ember/helper` also
exports `uniqueId`, but A3 doesn't use it.
