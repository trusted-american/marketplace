## @ember/string and @ember/template

### @ember/string (v4, standalone package)

`import { camelize, capitalize, classify, dasherize, decamelize, underscore, w } from '@ember/string';`

Casing utilities only — **`htmlSafe` is not exported** by `@ember/string` 4.x.

```ts
camelize('enrollment-log');   // 'enrollmentLog'   (app/builders/functions.ts builds resource paths this way)
dasherize('enrollmentLog');   // 'enrollment-log'
capitalize('visa');           // 'Visa'           (card brands in app/components/viewers/stripe/subscription.gts)
underscore('createdAt');      // 'created_at'
classify('enrollment-log');   // 'EnrollmentLog'
w('a b  c');                  // ['a', 'b', 'c']
```

`capitalize` is also usable as a template helper once imported:
`{{capitalize @paymentMethod.card.brand}}`. Pluralization comes from
`@warp-drive/utilities/string` (`pluralize`), not `@ember/string`.

### @ember/template — `trustHTML`

`import { trustHTML, type TrustedHTML } from '@ember/template';`

Marks a string as HTML the template must not escape. A3 uses it (~30 files) for:

```gts
{{! computed inline styles }}
<Ratio style={{trustHTML "--bs-aspect-ratio: 125%;"}}>…</Ratio>
```

```ts
// app/components/client-icon.gts — style string built from app-computed values
return trustHTML(`width: ${width}; height: ${width}; background-color: ${color}`);
```

and for helpers that assemble markup from translations plus **escaped** user data
(`app/helpers/plan-benefits-truncated.ts` escapes with `escapeHtmlAttr` from
`a3/utils/plan-benefits`).

Rules:
- Never pass user- or Firestore-supplied text to `trustHTML` unescaped. A3 has no HTML
  sanitizer dependency (no DOMPurify) — escape, or render as text.
- Translations with markup use `{{t "key" htmlSafe=true}}` (ember-intl escapes the
  interpolated values), e.g. `app/components/contracting-form.gts`.
- Use `trustHTML`, not `htmlSafe` (`@ember/template` still exports `htmlSafe` as an older
  alias; A3 code is written with `trustHTML`).
- No `{{{triple-curlies}}}` in A3 templates.
