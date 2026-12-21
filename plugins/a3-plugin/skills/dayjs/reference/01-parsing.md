## Parsing

### From various input types

```ts
import dayjs from 'dayjs';

dayjs(); // now
dayjs('2024-03-15'); // ISO date string (parsed as LOCAL midnight)
dayjs('2024-03-15T10:30:00.000Z'); // ISO with offset
dayjs(new Date()); // JS Date (what A3 model attrs give you)
dayjs(1710489600000); // Unix ms
dayjs.unix(1710489600); // Unix seconds (core, no plugin)
dayjs(dayjs('2024-03-15')); // clone
```

Parsing with a custom format string (`dayjs('15-03-2024', 'DD-MM-YYYY')`) needs the
`customParseFormat` plugin, which A3 does **not** extend anywhere. If you need it, extend it
in your file (see SKILL.md). For imported spreadsheet dates, read how
`app/utils/enrollment-log.ts` (`enrollmentLogDate`) parses them before adding a new parser.

### What A3 hands you

- **Ember models:** `@attr('null-timestamp')` / `timestamp` attrs are already `Date`s. The
  transforms in `app/transforms/` convert Firestore `Timestamp`s on deserialize. Use
  `dayjs(model.createdAt)` directly.
- **Cloud Functions:** documents read with the Admin SDK hold `Timestamp`s. Convert with
  `.toDate()` first:

  ```ts
  if (license.effectiveAt && dayjs().isBefore(license.effectiveAt.toDate())) {
    // …
  }
  ```

  (`functions/src/utils/license-status.ts`)

### Validation

```ts
dayjs('2024-03-15').isValid(); // true
dayjs('not a date').isValid(); // false
dayjs(null).isValid(); // false
dayjs(undefined).isValid(); // true — undefined means "now"!
```

Check for nullish values **before** calling `dayjs(value)`: `dayjs(undefined)` is the
current time, not an invalid date. Formatting an invalid date returns the string
`"Invalid Date"`.

### Getters

```ts
const d = dayjs('2024-03-15T10:30:45.123');
d.year(); // 2024
d.month(); // 2 (0-indexed: March = 2)
d.date(); // 15 (day of month)
d.day(); // 5 (day of week, 0 = Sunday)
d.hour(); // 10
d.toDate(); // JS Date
d.valueOf(); // ms since epoch
d.unix(); // seconds since epoch
d.toISOString();
```
