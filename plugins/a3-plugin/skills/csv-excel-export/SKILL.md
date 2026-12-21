---
name: csv-excel-export
description: CSV/Excel import and export in A3 — the frontend csv service (papaparse + SheetJS xlsx parsing), xlsx service (ExcellentExport + SheetJS workbooks), download/zip utils (fflate), and the backend export pipeline in functions/src/utils/export.ts (export-to-csv, node-xlsx) behind the exports collection trigger
version: 0.2.0
---

# CSV and Excel in A3

Spreadsheet work goes through two Ember services and one backend utility. Do not import the
libraries directly in components or routes; call the service. `exceljs` is not installed
anywhere in A3.

| Where | Library | Used for |
|---|---|---|
| `app/services/csv.ts` (`csv`) | `papaparse` `parse`, `xlsx` (SheetJS) `read`/`sheet_to_json` | **Import**: CSV or XLSX file to `Record<string, string>[]` |
| `app/services/xlsx.ts` (`xlsx`) | `excellentexport`, `xlsx` (SheetJS) | **Client-side export**: array of rows to a downloaded `.xlsx` |
| `functions/src/utils/export.ts` | `export-to-csv`, `node-xlsx` | **Server-side export** of whole collections to CSV/XLSX in Cloud Storage |
| `app/utils/zip-files.ts` | `fflate` `zipSync` | Zipping `File`s the browser already holds |
| `app/utils/download.ts` | none | Clicking an anchor for a data URL (`download(base64DataUri, name)`) |

The npm `xlsx` package stops at 0.18.5. Newer SheetJS releases (including parser security
fixes) are published only on cdn.sheetjs.com, so `pnpm update` will not move it.

## Import: `csv` service

```ts
import { service } from '@ember/service';
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import type Csv from 'a3/services/csv';

export default class Importer extends Component {
  @service declare csv: Csv;

  @tracked rows: Record<string, string>[] = [];

  parse = async (file: File) => {
    const rows = await this.csv.parse(file); // CSV or .xlsx, detected by extension or MIME type
    this.rows = this.csv.trim(rows); // trims header keys, drops blank headers
  };
}
```

- `parse(file)` returns `Promise<Record<string, string>[]>`, keyed by header row, with
  all-empty rows removed.
  - CSV goes through Papa with `header: true, skipEmptyLines: true`.
  - XLSX reads only the **first sheet** with `cellDates: true` and
    `sheet_to_json(…, { defval: '', blankrows: false, raw: false })`. Every cell is coerced to a
    string (dates become ISO strings) and SheetJS `__EMPTY*` columns are dropped.
- The result is wrapped in `waitForPromise` from `@ember/test-waiters`, so `await click(…)` in
  tests waits for the rows. Keep that if you add another parse path.
- Callers: `app/components/editors/csv-import.gts` (generic, with a column-to-attribute
  `schema` mapping, `belongsTo` lookups by id, and a `[Notes]` pseudo-target),
  `app/components/csv-import.gts` (enrollments), and
  `app/components/enrollment-log-import.gts`.

## Client-side export: `xlsx` service

```ts
// Types exported by app/services/xlsx.ts, and the shape of its two methods
export interface RichCell { text: string; hyperlink?: string }
export type SheetCell = string | null | undefined | RichCell;
export interface XlsxSheet { name: string; data: SheetCell[][] }

interface XlsxServiceMethods {
  export(data: SheetCell[][], options: { sheetName?: string; fileName?: string }): void;
  exportBook(sheets: XlsxSheet[], options: { fileName?: string }): boolean; // false if no sheets
}
```

- `export` writes one sheet through `ExcellentExport.convert({ format: 'xlsx', filename,
  openAsDownload: true }, [{ name, from: { array } }])`. `RichCell`s are flattened to text.
- `exportBook` builds a multi-sheet workbook with SheetJS (`aoa_to_sheet`,
  `book_append_sheet`, `writeFile`). It keeps hyperlinks (`cell.l = { Target }`) and sanitizes
  and dedupes sheet names to Excel's 31-character limit.
- Row 0 is the header row. Translate headers with `intl.t('models.<model>.attrs.<attr>.label')`.

From `app/templates/admin/carriers/carrier.gts`:

```ts
const headers = [
  this.intl.t('models.user.attrs.lastName.label'),
  // …
  this.intl.t('models.producer.attrs.npn.label'),
];
const records = data.users.map(({ lastName, firstName, email, npn }) => [lastName, firstName, email, npn]);

this.xlsx.export([headers, ...records], {
  fileName: `export_${this.args.model.carrier.name}_${this.intl.t('models.user.plural')}`,
});
```

Other callers: `app/templates/admin/agencies/agency.gts`, `app/components/tma/purl-log.gts`
(`export`), and `app/controllers/admin/reports/contracts.ts` (`exportBook`, which shows a
warning flash for an empty export).

## Server-side export (large or filtered lists)

Lists export whole Firestore queries on the backend instead of in the browser:

1. The list controller creates an `export` record, e.g. `app/controllers/admin/clients/list.ts`
   `createExport`: `store.createRecord('export', { collectionName, params, sortBy,
   sortAscending, name })`. `params` comes from the list query's meta. The export editor
   (`app/components/editors/export.gts`) sets `columns` as a JSON string of
   `{ fieldPath: label }`. Saving goes through `@notify(tKey('models.export.actions.save.success'), …)`
   and then transitions to `admin.settings.exports`.
2. `functions/src/firestore/exports/write.ts` (`initiate`, `onDocumentWritten` on
   `exports/{export}` with 8 GiB memory and a 540 s timeout) runs while `status === 'building'`.
   It first rebuilds the scope with `secureExportScope`. Admins pass through. Everyone else may
   export only `AGENT_COLLECTIONS` (`clients`, `enrollments`), with single-segment columns or
   dotted columns from `AGENT_ALLOWED_DOTTED_COLUMNS`, and gets `user == self` forced into the
   params. It then calls `getData` →
   `extractFields` (`deepFind` follows dotted paths and `DocumentReference`s with a per-export
   cache) → `writeFile` → `uploadFile` → `removeFile`. Finally it sets `{ status: 'complete',
   url, size }`, or `{ status: 'error' }` on failure.
3. `functions/src/utils/export.ts` details:
   - `writeFile(columns, rows, { isCSV })` writes into its own `mkdtemp` folder. CSV uses
     `export-to-csv` (`mkConfig({ columnHeaders: [{ key, displayLabel }] })`, `generateCsv`,
     `asString`). XLSX uses `node-xlsx` `build([{ name: 'Export', data, options: {} }])`.
   - `uploadFile(id, file)` uploads to `exports/<id>/<name>`, makes it public, and returns the
     `mediaLink`.
   - `transform()` normalizes cells: `Timestamp` becomes a midnight `Date`, arrays are joined
     with `\n`, and some name/email/address fields are upper-cased.
   - `getData` falls back to an in-memory sort when Firestore reports a missing composite index
     (error code 9).
4. `functions/src/https/stripe/commissions.ts` reuses `writeFile(…, { isCSV: true })` +
   `uploadFile` + `removeFile` for commission CSVs.

Export columns come from the schemas the route template passes to `EditorsExport @schemas`.
For example, `app/templates/admin/clients/list.gts` passes `@controller.schemas.default` and
`.membership`, which come from `schemasClient(this)` in `app/utils/schemas/`. Collection-specific cell logic lives in
the `extractFields` callback in `exports/write.ts`. A dotted column that agents should be able
to export must also be added to `AGENT_ALLOWED_DOTTED_COLUMNS`.

## Zips and downloads

- `zipFiles(entries: readonly ZipEntry[]): Promise<Blob>` (`{ name, file }`, `/` for folders).
  It stores entries without compression (they are PDFs) and renames duplicates to
  `name (2).ext`. It is used with the re-exported `downloadBlob(blob, name)` in
  `app/components/enrollment-log-loose-files.gts`.
- `download(dataUri, name)` is for base64 data URLs, e.g. the merged PDF from the `pdf` service
  in `app/models/enrollment.ts` `download()` (see the `pdf-tools` skill).

## Tests

Unit tests already cover `tests/unit/services/csv-test.ts`, `xlsx-test.ts`,
`tests/unit/utils/download-test.ts`, and `zip-files-test.ts`. Backend tests are in
`functions/src/tests/utils/export-test.ts`, `export-file-test.ts`, and
`stripe-commissions-export-test.ts`. Extend the matching file. Tests run in CI and are never
run locally.
