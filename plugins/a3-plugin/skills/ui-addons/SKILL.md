---
name: ui-addons
description: Index of A3's document and data-processing libraries — pdf-lib/pdfjs-dist (pdf service), papaparse/SheetJS/ExcellentExport (csv and xlsx services), fflate zips, signature_pad, and docx-preview Word rendering in the file inspector — with the A3 file that wraps each one
version: 0.2.0
---

# Document and Data Libraries in A3

Each library is wrapped in one A3 service, util, or component. Call the wrapper; don't import
the library somewhere new. `exceljs` is not installed.

| Library (installed) | A3 wrapper | Skill |
|---|---|---|
| `pdf-lib` 1.17, `pdfjs-dist` 5 | `app/services/pdf.ts` (`pdf`): `extractText`, `countPages` (pdfjs, worker via Vite `?worker`); `createDoc`, `downloadDocs`, `mergeDocs`, `addTextToDoc`, `addImageToDoc`, `exportDoc` (pdf-lib, returns a base64 data URI) | `pdf-tools` |
| `papaparse` 5, `xlsx` (SheetJS 0.18.5) | `app/services/csv.ts` (`csv`): `parse(file)` for CSV or XLSX, `trim(rows)` | `csv-excel-export` |
| `excellentexport` 3, `xlsx` | `app/services/xlsx.ts` (`xlsx`): `export(rows, opts)`, `exportBook(sheets, opts)` | `csv-excel-export` |
| `export-to-csv`, `node-xlsx` (functions) | `functions/src/utils/export.ts`, the server-side exports pipeline | `csv-excel-export` |
| `fflate` | `app/utils/zip-files.ts`: `zipFiles(entries)` → `Blob`, plus the `downloadBlob` re-export | `csv-excel-export` |
| `signature_pad` 5 | `app/components/editors/signature.gts`: draws a signature and stores `toDataURL()` on the model's `url` attr | `signature-pad` |
| `docx-preview` | `app/components/file-inspector.gts`: `renderWordDoc` modifier | below |

## docx-preview

`FileInspector` renders `.docx` files inline with a function-based modifier from
`ember-modifier`. The pattern is in `app/components/file-inspector.gts`:

```ts
import * as docxPreview from 'docx-preview';
import { modifier } from 'ember-modifier';

const renderWordDoc = modifier<{
  Args: { Positional: [string | Blob] };
  Element: HTMLDivElement;
}>((element, [source]) => {
  const controller = new AbortController();

  void (async () => {
    try {
      const data = source instanceof Blob ? source : await (await fetch(source)).blob();
      if (controller.signal.aborted) {
        return;
      }
      element.replaceChildren(); // renderAsync appends
      await docxPreview.renderAsync(data, element, undefined, {
        className: 'tw:max-w-full',
        inWrapper: true,
      });
    } catch {
      // read failures surface via FileInspector.hasError; parse failures leave it empty
    }
  })();

  return () => controller.abort();
});
```

- Pass the `Blob` when you have it. Re-fetching a revoked `blob:` URL throws an unhandled
  `Failed to fetch`, which fails QUnit.
- To preview a file anywhere else, render `FileInspector` instead of calling `docx-preview`
  again.

## Downloads

- `app/utils/download.ts`: `download(dataUri, name)` clicks a temporary anchor. Use it for
  `pdf.exportDoc()` output.
- `downloadBlob(blob, name)` (from `a3/utils/storage-file`, re-exported by
  `a3/utils/zip-files`) is for `Blob`s.
