---
name: dayjs
description: Day.js 1.11 in A3 — per-file dayjs.extend() plugin convention (no central setup), the plugins A3 actually uses frontend and backend, UTC-day handling for date-only fields, and pointers to the design system timestamp/fromNow helpers for template formatting
version: 0.2.0
---

# Day.js in A3

`dayjs` 1.11 is a dependency of both the app (~30 files) and `functions/` (a handful of
utils/triggers). Import it as `import dayjs from 'dayjs';`.

## How to use this skill

This file is the index. Read only the reference file your task needs.

| File | Covers |
|------|--------|
| `reference/01-parsing.md` | Parsing input, validation, what date types A3 hands you |
| `reference/02-formatting.md` | Format tokens and the format strings A3 really uses |
| `reference/03-manipulation.md` | add/subtract/startOf/endOf, setters, `duration` |
| `reference/04-comparison.md` | isBefore/isAfter/isSame, `isSameOrBefore`, diff |
| `reference/07-utc-and-timezone-handling.md` | UTC plugin and A3's UTC-day rule for date-only fields |

## In templates: use the DS helpers, not dayjs

For displaying dates in GTS, use the design-system helpers from the
`@trusted-american/ember` barrel (both use dayjs internally). The **`taia-design-system`**
skill documents them. Real usages:

```gts
import type { TOC } from '@ember/component/template-only';
import { fromNow, timestamp } from '@trusted-american/ember';
import type EnrollmentModel from 'a3/models/enrollment';

const EnrollmentDates: TOC<{ Args: { enrollment: EnrollmentModel } }> = <template>
  {{timestamp @enrollment.createdAt format="date"}}
  {{timestamp @enrollment.effectiveAt utc=true format="numberDate"}}
  {{fromNow @enrollment.createdAt}}
</template>;

export default EnrollmentDates;
```

`timestamp` formats: `date` (`MMM D, YYYY`), `time` (`h:mm A`), `numberDate`
(`MM/DD/YYYY`), `year`, `full`. With no format you get "Today/Yesterday/Tomorrow at
h:mm A", or else `MMM D, YYYY at h:mm A`. Pass `utc=true` for date-only fields.

`timestamp` is also a plain function you can call in TS (`import { timestamp } from
'@trusted-american/ember'`, e.g. `app/models/enrollment.ts`). Reach for raw dayjs only for
date math, building ranges, or chart buckets.

## No central setup: extend plugins in the file that uses them

A3 has **no** dayjs initializer or shared setup module. Files that call a plugin method
import and extend the plugin themselves, at module scope:

```ts
import dayjs from 'dayjs';
import quarterOfYear from 'dayjs/plugin/quarterOfYear';

dayjs.extend(quarterOfYear);
```

(`app/components/date-range-filter.gts`). `dayjs.extend` mutates the global instance, so a
plugin extended in one module often "works" elsewhere by accident. A few files depend on
that: `app/components/editors/enrollment.gts` and
`app/templates/admin/enrollments/enrollment/index.gts` call `.utc()`, and
`app/components/viewers/user.gts` calls `dayjs.weekdays()`, without extending. Don't copy
them. The behavior depends on module load order (route splitting, isolated tests), so
always extend in your own file. Extending twice is harmless.

In `functions/` (ESM, `moduleResolution: nodenext`) plugin imports need the `.js` suffix:

```ts
import dayjs from 'dayjs';
import utc from 'dayjs/plugin/utc.js';

dayjs.extend(utc);
```

(`functions/src/utils/timestamp.ts`)

## Plugins A3 actually extends

| Plugin | Where |
|---|---|
| `utc` | `app/components/affiliation-picker.gts`, `app/models/enrollment.ts`, `app/models/statement.ts`, `functions/src/utils/timestamp.ts` |
| `duration` | `app/models/enrollment.ts` (`dayjs.duration(end.diff(start))` → `"Xd Yh Zm"`) |
| `relativeTime` | `app/components/user-icon.gts` (`dayjs(updatedAt).fromNow(true)`) |
| `localeData` | `app/components/charts/enrollment-heatmap.gts` (`dayjs.weekdays()`), `app/models/statement.ts`, `functions/src/firestore/statements/write.ts` |
| `isoWeek` | `app/components/charts/enrollment-heatmap.gts` |
| `isSameOrBefore` | `app/components/charts/enrollment-today.gts` |
| `quarterOfYear` | `app/components/date-range-filter.gts` |
| `weekday` | `app/components/editors/user.gts`, `app/components/weekly-hours.gts` |

Inside the design system (not A3 code): `timestamp` extends `isToday`, `isTomorrow`,
`isYesterday`, `utc`; `fromNow` extends `relativeTime` + `updateLocale` and **calls
`dayjs.updateLocale('en', { relativeTime })` every time it runs**. So the global `en`
relative-time strings can change under raw `.fromNow()` calls elsewhere in the app.
Prefer the helper for relative times.

Not used anywhere in A3: `customParseFormat`, `timezone`, `isBetween`, `isSameOrAfter`,
`weekOfYear`, `advancedFormat`. Adding one is fine; extend it in the file that uses it.

## Date types you'll receive

- **Frontend models:** `timestamp`/`null-timestamp` attrs are already JS `Date`s (the
  transforms in `app/transforms/` call `Timestamp.toDate()`). Pass them straight to
  `dayjs(date)`, with no `.toDate()`.
- **Cloud Functions:** Admin SDK `Timestamp`s must be converted first:
  `dayjs(license.expireAt.toDate())` (`functions/src/utils/license-status.ts`).
- **Date-only fields** (effective dates, birth dates, imported log dates) are stored as UTC
  midnight. Display and compare them by **UTC day** (`utc=true` in `timestamp`,
  `dayjs(date).utc()` in code), or users west of UTC see the previous day. See
  `reference/07-utc-and-timezone-handling.md`.

## Common mistakes

1. Day.js objects are **immutable**. `d.add(1, 'day')` returns a new instance.
2. `.month()` is **0-indexed** (January = 0).
3. Calling a plugin method (`.fromNow()`, `.utc()`, `dayjs.duration()`) in a file that
   didn't `dayjs.extend` the plugin.
4. Comparing instances with `===`. Use `isSame`/`isBefore`/`isAfter`.
5. Formatting a date-only field in local time (off-by-one day). Use UTC.
6. Writing `dayjs(x).format(...)` in a template helper when `timestamp` already covers it.
