## Comparison

### isBefore / isAfter / isSame (core)

```ts
const a = dayjs('2024-03-15');
const b = dayjs('2024-03-20');

a.isBefore(b); // true
a.isAfter(b); // false
a.isSame(b, 'month'); // true — granularity: year, month, week, day, hour, minute, second
```

They accept a Dayjs, `Date`, string or number. A real example from
`app/models/enrollment.ts`:

```ts
const threeMonthsAgo = dayjs().subtract(3, 'month').startOf('day');
return !dayjs(this.effectiveAt).isBefore(threeMonthsAgo);
```

### isSameOrBefore (plugin)

Extended in `app/components/charts/enrollment-today.gts`:

```ts
import isSameOrBefore from 'dayjs/plugin/isSameOrBefore';
dayjs.extend(isSameOrBefore);

d.isSameOrBefore(other, 'hour');
```

`isSameOrAfter` and `isBetween` are separate plugins that A3 doesn't extend. Either extend
them in your file or write `!a.isBefore(b)` / `!a.isAfter(b)` as the existing code does.

### diff

```ts
b.diff(a); // milliseconds
b.diff(a, 'day'); // 5 (truncated)
b.diff(a, 'day', true); // float
dayjs().diff(updatedAt, 'hour'); // app/components/user-icon.gts
```

### Comparing date-only fields

Compare UTC calendar days, not local instants (see
`07-utc-and-timezone-handling.md`):

```ts
const toDay = (date: Date) => dayjs(date).utc().format('YYYY-MM-DD');
```

(`app/components/affiliation-picker.gts`. Equal strings mean the same day, and
`YYYY-MM-DD` strings also sort and compare correctly as strings.)
