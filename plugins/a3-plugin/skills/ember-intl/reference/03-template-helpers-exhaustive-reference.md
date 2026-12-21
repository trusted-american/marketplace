## Template Helpers (ember-intl 8, strict-mode GTS)

Every helper is a named export of `ember-intl` and must be imported. The dashed classic names
(`{{format-number}}`, `{{format-date}}`, `{{format-relative}}`, `{{t-key}}`) don't exist in GTS.
Relative time is `formatRelativeTime`; there's no `formatRelative`.

```ts
import {
  formatDate,
  formatDateRange,
  formatDisplayName,
  formatList,
  formatMessage,
  formatNumber,
  formatRelativeTime,
  formatTime,
  t,
  tKey,
} from 'ember-intl';
```

In A3 app code only `t`, `tKey` and `formatNumber` show up in templates. Dates are formatted with the
DS `timestamp` helper or dayjs (see `taia-design-system`, `dayjs`). Reach for the others only
when you need them.

### `t`: translate a key

```gts
import { Badge } from '@trusted-american/ember';
import { t } from 'ember-intl';

<template>
  {{t "routes.admin.accounting.title"}}
  {{t "goTo" route=@routeName}}
  {{t "titles.create" model=(t "models.client.singular")}}
  <Badge @label={{t "models.client.attrs.lostReason.opts.unqualified"}} />
</template>
```

- Named args fill ICU arguments (`{route}`, `{model}`, `{count}`).
- `htmlSafe=true` returns a `SafeString` so markup in the translation renders. A3 uses it for
  strings with links, for example in `app/components/contracting-form.gts`. Only use it on translation text you
  control. Never interpolate user input into an `htmlSafe` message.
- To translate a key held in a variable, call `{{t this.key}}` or `{{t (get MAP value)}}`. See
  `08-common-a3-patterns.md` for the lint-friendly way to build such keys.

### `formatNumber`

```gts
import { formatNumber } from 'ember-intl';

<template>
  {{formatNumber this.likely}}                                        {{! 1,234 }}
  {{formatNumber amount style="currency" currency="USD"}}             {{! $1,234.56 }}
  {{formatNumber ratio style="percent" maximumFractionDigits=1}}      {{! 75.6% }}
  {{formatNumber total notation="compact"}}                           {{! 1.2K }}
</template>
```

`style="currency" currency="USD"` is the common A3 call (`app/components/lists/statement.gts`,
`app/components/lists/enrollment.gts`). Options are `Intl.NumberFormat` options: `style`, `currency`,
`currencyDisplay`, `currencySign`, `minimumFractionDigits`, `maximumFractionDigits`,
`minimumSignificantDigits`, `maximumSignificantDigits`, `notation`, `compactDisplay`, `unit`,
`unitDisplay`, `useGrouping`, `signDisplay`.

### `formatDate` / `formatTime` / `formatDateRange`

```gts
import { formatDate, formatDateRange, formatTime } from 'ember-intl';

<template>
  {{formatDate @date dateStyle="medium"}}                       {{! Mar 26, 2026 }}
  {{formatDate @date month="short" day="numeric"}}              {{! Mar 26 }}
  {{formatTime @date timeStyle="short"}}                        {{! 3:30 PM }}
  {{formatDateRange @start @end dateStyle="medium"}}            {{! Mar 1 – 26, 2026 }}
</template>
```

Options are `Intl.DateTimeFormat` options (`dateStyle`, `timeStyle`, `year`, `month`, `day`,
`weekday`, `hour`, `minute`, `hour12`, `timeZone`, `timeZoneName`). Values may be `Date`, number or
ISO string. `null`/`undefined` render as an empty string.

### `formatRelativeTime`

```gts
import { formatRelativeTime } from 'ember-intl';

<template>
  {{formatRelativeTime -3 unit="day"}}                  {{! 3 days ago }}
  {{formatRelativeTime -1 unit="day" numeric="auto"}}   {{! yesterday }}
</template>
```

It takes a signed number plus a `unit`, not a date. For "time since a timestamp", use the DS
`fromNow` helper or dayjs instead.

### `formatList`, `formatMessage`, `formatDisplayName`

```gts
import { formatList, formatMessage } from 'ember-intl';

<template>
  {{formatList this.names type="conjunction"}}            {{! A, B, and C }}
  {{formatMessage "{count, plural, one {# item} other {# items}}" count=3}}
</template>
```

Don't use `formatMessage` for app copy, because it bypasses the translation files. It's only for messages that
arrive at runtime.

### `tKey`

`tKey<T extends string>(key: T): T` returns its argument unchanged. Use it in TS wherever a key is
stored instead of translated right away (decorator args, lookup maps) so the linter can see it.
Then translate later with `{{t value}}` or `this.intl.t(value)`.
