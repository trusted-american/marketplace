---
name: ember-model-validator
description: ember-model-validator 4.8 as A3 uses it — @modelValidator applied once in app/models/-model.ts, models declare `validations: ValidationsConfig`, the supported validators and options (allowBlank, if, message, errorAs), validate({ only, except }), the central validate() in app/components/form.gts, and FormErrors display
version: 0.2.0
---

# ember-model-validator (A3)

Client-side validation that runs before a save. It is a UX check only — the server-side
check is the collection's `valid()` function in `firestore.rules` (see `firestore-rules`).

## Setup — already done, don't repeat it

`@modelValidator` is applied **once**, to the shared base in `app/models/-model.ts`:

```ts
import Model from '@warp-drive/legacy/model';
import { type ValidatedModel, modelValidator } from 'ember-model-validator';

interface _Model extends ValidatedModel, Model {} // https://github.com/microsoft/TypeScript/issues/4881

@modelValidator
class _Model extends Model {
  // …
}

export default _Model;
```

Every model that extends `./-model`, `BaseModel`, `FileModel` or `NoteModel` therefore has
`validate()`. A model only declares its rules:

```ts
import type { ValidationsConfig } from 'ember-model-validator';

export default class KnowledgeHubCategoryModel extends BaseModel {
  @attr('string') declare title: string;
  @attr('number') declare order: number;

  validations: ValidationsConfig = {
    title: { presence: true },
    order: { presence: true, numericality: { allowBlank: true } },
  };
}
```

There is no `buildValidations`, `validator()` or mixin in 4.8. Models that declare
`validations` today: `affiliation`, `client`, `client-form`, `enrollment`, `inquiry`,
`inquiry-enrollment`, `knowledge-hub-category`, `learning-module`, `license`, `message`,
`statement`, `tma-referral`.

## Validators (the complete 4.8 list)

`presence`, `absence`, `acceptance`, `format`, `length`, `email`, `zipCode`, `color`,
`subdomain`, `URL`, `inclusion`, `exclusion`, `match`, `date`, `numericality`, `custom`,
`mustContainCapital`, `mustContainLower`, `mustContainNumber`, `mustContainSpecial`,
`relations`. There is **no** `confirmation` validator (use `match: 'otherField'`).

| Validator | Value | Notes |
|-----------|-------|-------|
| `presence` | `true` or options | async relationships check `.content` |
| `format` | `{ with: RegExp }` | skipped when the value is empty |
| `length` | `n`, `[min, max]`, `{ is }` / `{ minimum, maximum }` | |
| `inclusion` / `exclusion` | `{ in: [...] }` | |
| `acceptance` | `true` or `{ accept: [...] }` | A3 uses `accept` lists as enums (`enrollment.status`, `period`) |
| `numericality` | `true` or `{ onlyInteger, even, odd, greaterThan, greaterThanOrEqualTo, equalTo, lessThan, lessThanOrEqualTo }` | |
| `date` | `true` or `{ before, after }` | `client.medicarePartAEffectiveAt: { date: { before: '2100-01-01', allowBlank: true } }` |
| `match` | `'otherAttr'` or `{ attr }` | |
| `custom` | `fn`, `{ validation: fn, message }`, or an array of either | `fn(key, value, model) => boolean` |
| `relations` | `['belongsTo']` / `['hasMany']` | also validates the related record(s) |

## Options

Set these inside one validator's options object, e.g. `presence: { if: … }` or
`custom: { validation, message, if }`: `allowBlank: true` (skip when empty),
`if: (key, value, model) => boolean` (skip when false), `message` (a string, or
`(key, value, model) => string`), and `errorAs` (report the error under another key).
`allowBlank` and `if` are not read from entries inside a `custom: [...]` array.
**`unless` does not exist.** An unknown option is silently ignored, so negate inside `if`.

```ts
// app/models/license.ts — user or agency, whichever is set
validations: ValidationsConfig = {
  user: {
    presence: {
      if: (_key: string, _value: AgencyModel, license: LicenseModel): boolean =>
        !license.belongsTo('agency').value(),
    },
  },
  agency: {
    presence: {
      if: (_key: string, _value: AgencyModel, license: LicenseModel): boolean =>
        !license.belongsTo('user').value(),
    },
  },
  state: { presence: true },
  licenseNumber: { presence: true },
};
```

```ts
// app/models/tma-referral.ts — several custom checks on one field (comments trimmed)
user: {
  presence: true,
  custom: [
    {
      validation: (_key: string, _value: unknown, model: TmaReferralModel): boolean => {
        const referrer = model.belongsTo('referrer').id();
        const user = model.belongsTo('user').id();
        return !referrer || !user || referrer !== user;
      },
      message: 'An agent cannot refer a contact to themselves',
    },
    {
      validation: (_key: string, _value: unknown, model: TmaReferralModel): boolean =>
        canAccessTma(model.user.content),
      message: 'This agent cannot access TMA',
    },
  ],
},
```

Other real examples: `client-form.ts` (`custom` with `if: … model.isNew`),
`learning-module.ts` (`custom` URL check with `allowBlank`), `statement.ts` (`custom` as a
bare function), `inquiry.ts` (`relations: ['hasMany']`), `enrollment.ts`
(`relations: ['belongsTo']`, `acceptance` enums).

## Running validation

`validate(options?)` is synchronous and returns `boolean`. It clears `record.errors`, runs
every rule, and pushes failures into `record.errors` (the WarpDrive `Errors` object).

```ts
model.validate();                                  // all rules
model.validate({ only: ['title'] });               // one attribute
model.validate({ only: ['user:presence'] });       // one rule on one attribute
model.validate({ except: ['emails'] });
model.validate({ addErrors: false });              // check without touching record.errors
```

You rarely call it yourself. `app/components/form.gts` does it for every form:

```ts
@action
@checkValidity
submit(event: Event) {
  const { model } = this.args;

  const valid = model.validate();
  if (!valid) {
    return;
  }

  this.args.onSave(model, event);
}
```

Use it as `<Form @model={{@model}} @onSave={{this.save}}>` (import from
`a3/components/form`). `checkValidity` (`@trusted-american/ember/utils/check-validity`)
calls `preventDefault()` and runs the browser's native constraint check on the `<form>`
first (adding `was-validated` when it fails), so `required`/`type` attributes on inputs
still matter. The other direct caller is `app/components/csv-import.gts`,
which validates each imported enrollment.

## Showing errors

`a3/components/form/errors` renders `record.errors` as a danger `Alert`:

```gts
import FormErrors from 'a3/components/form/errors';

<FormErrors @errors={{@model.errors}} />
```

`a3/components/editor-toolbar.gts` already includes it, so editors built on it show errors
without extra markup. `FormErrors` prefixes lowercase fragments with the attribute name
(`firstName can't be blank.`) and shows messages that start with a capital letter as-is —
write custom `message`s as full sentences. The built-in messages are the addon's English
defaults (`can't be blank`, `is invalid`); A3 sets no `validatorDefaultLocale`.

## Checklist

- Add `validations` to the model; never re-apply `@modelValidator`.
- Keep it in step with `valid()` in the collection's rules block — the rules are what
  actually reject bad data.
- Use only the validators and options listed above.
- Prefer `belongsTo('x').id()` / `.value()` inside `if`/`custom` (no fetch).

## Further reading

- https://github.com/esbanarango/ember-model-validator (README for 4.x)
