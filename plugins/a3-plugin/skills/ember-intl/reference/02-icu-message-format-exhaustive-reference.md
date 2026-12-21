## ICU Message Format

Every value in `translations/**/en-us.yml` is parsed as an ICU message by formatjs. A3 mostly uses
plain arguments, `plural` and `{x, number}`. `select`, `selectordinal`, and inline dates are valid,
but no A3 translation uses them yet.

### YAML quoting first

Quote a value (single quotes are the A3 norm) when it starts with `{`, contains `: `, starts
with a quote, or would otherwise be read as a YAML number/boolean (`'2026'`, `'True'`, `'Yes'`).
`translations/en-us.yml` quotes `year: '2026'`, `true: 'True'`, and `yes: 'Yes'` for this reason.

### Arguments

```yaml
goTo: Go to {route}                     # translations/en-us.yml
searchModel: Search {model}…            # buttons.searchModel
```

```gts
{{t "buttons.searchModel" model=(t "models.client.plural")}}
```

```ts
this.intl.t('goTo', { route: name });
```

A name can appear more than once, and order doesn't matter. A missing argument throws a formatjs error at
render, so pass every argument the message names.

### `plural`

```yaml
days: '{count, plural, one {# day} other {# days}}'
title: "{count, plural, one {# file} other {# files}} won't be attached to a row"
confirm: 'Merge {count, plural, =1 {1 contact} other {# contacts}} into {name}? …'
```

- Syntax is `{arg, plural, [=N {…}]… [category {…}]… other {…}}`. `other` is required.
- English categories are `one` and `other`. Use `=0` / `=1` for exact matches, and they win over categories.
- `#` renders the number formatted for the locale (`1,234`).
- The argument must be a number. Pass `count=@files.length`, not a string.

### `{x, number}`

```yaml
showing: 'Showing {shown, number} of {total, number}'
summary: '{total, plural, one {# recipient} other {# recipients}} · {submitted, number} submitted'
```

Skeletons work too: `{amount, number, ::currency/USD}`, `{rate, number, ::percent}`,
`{n, number, ::compact-short}`. For money, A3 mostly formats in the template with `formatNumber` and passes the string
in.

### `select` (available, unused in A3)

```yaml
role: '{role, select, admin {Administrator} agent {Agent} other {User}}'
```

`other` is required. For enum labels A3 uses one key per value under `attrs.<attr>.opts`
instead (see `08-common-a3-patterns.md`), which keeps every value visible to the linter.

### Dates inline (available, unused in A3)

`{d, date, short|medium|long|full}` and `{d, time, short|medium|long|full}`. A3 formats dates
outside the message (DS `timestamp` helper, dayjs or `intl.formatDate`) and passes a string.

### Escaping

- A single `'` is literal (`doesn't` works as is) unless it comes right before `{`, `}`, or (inside
  `plural`) `#`. In that case it starts a quoted literal run up to the next `'`.
- `'{'` prints a literal `{`. `''` prints one apostrophe inside a quoted run.
- HTML tags are plain text to ICU. They only render as markup with `htmlSafe=true`.
