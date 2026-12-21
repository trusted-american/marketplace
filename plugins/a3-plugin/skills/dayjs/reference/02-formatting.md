## Formatting

In templates, use the DS `timestamp` helper (see SKILL.md and the `taia-design-system`
skill). It already has A3's standard formats. Use `.format()` in TS for CSV/export
values, chart labels, and keys.

### Format tokens (core)

| Token | Output | Description |
|-------|--------|-------------|
| `YY` / `YYYY` | `24` / `2024` | Year |
| `M` / `MM` | `1-12` / `01-12` | Month |
| `MMM` / `MMMM` | `Jan` / `January` | Month name |
| `D` / `DD` | `1-31` / `01-31` | Day of month |
| `d` | `0-6` | Day of week (0 = Sunday) |
| `dd` / `ddd` / `dddd` | `Su` / `Sun` / `Sunday` | Day-of-week name |
| `H` / `HH` | `0-23` / `00-23` | 24-hour |
| `h` / `hh` | `1-12` / `01-12` | 12-hour |
| `m` / `mm` | `0-59` / `00-59` | Minute |
| `s` / `ss` | `0-59` / `00-59` | Second |
| `SSS` | `000-999` | Millisecond |
| `Z` / `ZZ` | `+05:30` / `+0530` | UTC offset |
| `A` / `a` | `AM` / `am` | Meridiem |
| `[text]` | `text` | Escaped literal, e.g. `[Today at] h:mm A` |

Tokens such as `Q`, `Do`, `X`, `x` need `advancedFormat`, which A3 doesn't extend.

### Format strings A3 uses

| String | Where |
|---|---|
| `MMM D, YYYY` | DS `timestamp` `format="date"` |
| `h:mm A` | DS `timestamp` `format="time"`; `app/components/charts/enrollment-today.gts` |
| `MM/DD/YYYY` | DS `timestamp` `format="numberDate"`; backend `functions/src/utils/timestamp.ts` |
| `MMM D, YYYY [at] h:mm A` | DS `timestamp` default / `format="full"` |
| `YYYY-MM-DD` | Day keys for comparison, e.g. `app/components/affiliation-picker.gts` |

Backend formatting goes through `functions/src/utils/timestamp.ts`:

```ts
export default function timestamp(
  date: Date,
  options?: { utc?: boolean },
): string {
  let d = dayjs(date);
  if (options?.utc) {
    d = d.utc(false);
  }
  return d.format('MM/DD/YYYY');
}
```

For locale-aware output in the UI, `this.intl.formatDate(value, { … })` from ember-intl is
also used (see the `ember-intl` skill).
