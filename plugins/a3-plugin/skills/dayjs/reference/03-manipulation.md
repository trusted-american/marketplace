## Manipulation

Every method returns a **new** instance. Day.js is immutable.

### Add / subtract

```ts
const d = dayjs('2024-03-15');
d.add(7, 'day');
d.add(1, 'month');
d.subtract(1, 'year');
d.add(1, 'month').subtract(1, 'day'); // chaining
```

Units: `year`, `month`, `week`, `day`, `hour`, `minute`, `second`, `millisecond` (short
forms `y`, `M`, `w`, `d`, `h`, `m`, `s`, `ms`). `quarter` needs `quarterOfYear`.

### startOf / endOf

```ts
d.startOf('day'); // 00:00:00.000
d.endOf('day'); // 23:59:59.999
d.startOf('month');
d.startOf('week'); // Sunday in the default en locale
d.startOf('isoWeek'); // Monday (isoWeek plugin)
```

Real A3 pattern: preset date ranges in `app/components/date-range-filter.gts` (extends
`quarterOfYear`):

```ts
get presets(): Preset[] {
  const date = dayjs();
  return [
    {
      name: this.intl.t('components.dateRangeFilter.today'),
      startAt: date.startOf('day').toDate(),
      endAt: date.endOf('day').toDate(),
    },
    {
      name: this.intl.t('components.dateRangeFilter.last7Days'),
      startAt: date.subtract(7, 'day').startOf('day').toDate(),
      endAt: date.endOf('day').toDate(),
    },
    // …
  ];
}
```

Convert back with `.toDate()` before you assign to a model attr or pass to a Firestore
`where(…)`. Neither accepts a Dayjs.

### Setters

```ts
d.year(2025);
d.month(0); // January (0-indexed)
d.date(1);
d.hour(14);
dayjs().weekday(8); // weekday plugin: 0 = this week's Sunday (en), so 8 = next Monday (app/components/weekly-hours.gts)
```

### Durations (`duration` plugin)

Used in `app/models/enrollment.ts` to show elapsed time:

```ts
private getTimeDiff(startDate: Date, endDate?: Date): string {
  const start = dayjs(startDate);
  const end = dayjs(endDate);

  const diff = end.diff(start);
  const duration = dayjs.duration(diff);

  const days = Math.round(duration.asDays()).toString();
  const hours = Math.round(duration.asHours() % 24).toString();
  const minutes = Math.round(duration.asMinutes() % 60).toString();

  return `${days}d ${hours}h ${minutes}m`;
}
```

`duration.humanize()` also needs `relativeTime`.
