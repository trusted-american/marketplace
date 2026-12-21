## UTC and timezone handling

### A3 rule: date-only fields are UTC midnight

Effective dates, birth dates, and dates parsed from enrollment-log imports are stored as
**UTC midnight**. Shown in local time, a user behind UTC sees the previous day. So:

- **Templates:** `{{timestamp @enrollment.effectiveAt utc=true format="date"}}` (the DS
  helper calls `.utc(false)` when `utc` is set).
- **Code:** `dayjs(date).utc()` before `.year()`, `.format()`, or comparing:

  ```ts
  const effectiveAtYear = dayjs(effectiveAt).utc().year();
  ```

  (`app/components/editors/enrollment.gts`)
- **ember-intl formatting:** pass `timeZone: 'UTC'`, as
  `app/components/enrollment-log-row-contact.gts` does:

  ```ts
  return this.intl.formatDate(value, {
    timeZone: 'UTC',
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
  });
  ```

Instants (`createdAt`, `modifiedAt`, sent dates) are real moments. Show them in local time
(no `utc`).

### UTC plugin

```ts
import dayjs from 'dayjs';
import utc from 'dayjs/plugin/utc'; // functions/: 'dayjs/plugin/utc.js'
dayjs.extend(utc);

dayjs.utc('2024-03-15'); // parse as UTC
dayjs(date).utc(); // switch to UTC mode (same instant)
dayjs(date).utc(true); // keep local wall-clock time, relabel as UTC
dayjs.utc(x).local(); // back to local
dayjs().isUTC();
dayjs().utcOffset(); // minutes
```

### Named time zones

A3 does **not** use the `timezone` plugin (`.tz(...)`). Don't add per-zone conversion
unless a feature really needs a named zone. Cloud Functions run in UTC, so backend
`dayjs()` is already UTC wall-clock.
