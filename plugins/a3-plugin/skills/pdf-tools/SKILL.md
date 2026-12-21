---
name: pdf-tools
description: PDF handling in A3 — the app/services/pdf.ts service that wraps pdfjs-dist 5 (text extraction and page counts, worker via Vite ?worker) and pdf-lib (create, merge, add text/images, export as a data URI for download); its callers and how to extend it
version: 0.2.0
---

# PDF tools in A3

All PDF work in A3 goes through **one frontend service, `app/services/pdf.ts`**
(`@service declare pdf: Pdf;`, registered as `service:pdf`). It uses two libraries:

| Library (installed) | Used for | Methods on the service |
|---|---|---|
| `pdfjs-dist` 5.x | Reading: text extraction, page count | `extractText(file)`, `countPages(file)` |
| `pdf-lib` 1.17 | Writing: create, merge, draw text/images, export | `createDoc()`, `downloadDocs(values)`, `mergeDocs(docs, { cover })`, `addTextToDoc(doc, lines)`, `addImageToDoc(doc, url)`, `exportDoc(doc)` |

What A3 does **not** do with PDFs: no AcroForm filling (`getForm()` is never called), no
canvas rendering or text layers with pdf.js, no custom fonts/fontkit, and no PDF
libraries in `functions/`. Stored PDFs are **viewed** with the browser's built-in viewer
through an `<object>` in `app/components/file-inspector.gts`, not with pdf.js.

## Setup — pdf.js worker via Vite `?worker`

The worker is set up once, at module scope in the service:

```ts
import * as pdfjs from 'pdfjs-dist';
import pdfjsWorker from 'pdfjs-dist/build/pdf.worker?worker';
import type { TextItem } from 'pdfjs-dist/types/src/display/api';

pdfjs.GlobalWorkerOptions.workerPort = new pdfjsWorker();
```

The `?worker` import is typed by `"vite/client"` in `tsconfig.json` `types`. Don't add a
`workerSrc` CDN URL or copy the worker into `public/`. Import `pdfjs-dist` only from this
service.

## Reading PDFs (pdf.js)

```ts
async extractText(file: File): Promise<string | null> {
  if (file.type !== 'application/pdf') {
    return null;
  }
  const data = await file.arrayBuffer();
  const doc = await pdfjs.getDocument({ data }).promise;
  const pages = await Promise.all(
    Array.from({ length: doc.numPages }, (_, i) => doc.getPage(i + 1)),
  );
  const texts = await Promise.all(pages.map((page) => page.getTextContent()));
  return texts
    .map(({ items }) => items.map((item) => (item as TextItem).str).join(''))
    .join('');
}
```

Both read methods take a local `File`/`Blob` (a file picked before upload) and return a
sentinel for non-PDFs (`null` from `extractText`, `-1` from `countPages`). Check for the
sentinel; don't expect an exception.

Callers:

| Caller | What it does |
|---|---|
| `app/models/enrollment-file.ts`, `app/models/statement-file.ts` | Override `save()`: if `this.url instanceof File`, store `extractText()` in the `keywords` attr (errors swallowed), then `super.save()` |
| `app/controllers/authenticated/enrollments/new.ts` | `countPages(firstFile.url as File)`; sets `enrollment.isFlagged = true` when fewer than 4 pages |

## Writing PDFs (pdf-lib)

The flow is always: build or load `PDFDocument`s → `exportDoc()` (a
`saveAsBase64({ dataUri: true })` string) → `download(data, name)` from
`a3/utils/download` (creates an `<a download>` and clicks it).

`downloadDocs()` reads stored files with **`storageBytes(value)` from
`a3/utils/storage-file`, not `fetch`**, so path-backed files are read as the signed-in
user through `storage.rules` (legacy download URLs are still fetched). Use the same helper
for any new code that loads stored PDFs.

Real callers:

- `EnrollmentModel.download(coverLines?)` (`app/models/enrollment.ts`) keeps the PDF
  files, merges them, and puts an optional text cover page first:

  ```ts
  const pdfDocs = await this.pdf.downloadDocs(urls);

  let options = undefined;
  if (coverLines) {
    let cover = await this.pdf.createDoc();
    cover = this.pdf.addTextToDoc(cover, coverLines);
    options = { cover };
  }

  const pdfDoc = await this.pdf.mergeDocs(pdfDocs, options);
  const data = await this.pdf.exportDoc(pdfDoc);
  download(data, name);
  ```

  Controllers call it inside `@loading`/`@notify` decorators, e.g.
  `app/controllers/admin/enrollments/enrollment.ts`:

  ```ts
  @action
  @loading(tKey('models.enrollment.actions.download.loading'))
  @notify(
    tKey('models.enrollment.actions.download.success'),
    tKey('models.enrollment.actions.download.error'),
  )
  async download(enrollment: EnrollmentModel) {
    const coverLines = await this.createCoverSheet();
    await enrollment.download(coverLines);
  }
  ```

- `downloadContract` in `app/templates/admin/users/user.gts` builds a text-only PDF of
  the user's contracting details (`createDoc` → `addTextToDoc` → `addImageToDoc` for the
  check image, errors ignored → `exportDoc` → `download`).

`addTextToDoc` writes 12pt lines, 50 per page, with a 16pt left margin, and adds pages as
needed. `addImageToDoc` fetches a PNG/JPEG URL and centres it at 50% scale on a new page.

## Extending

Add a method to `app/services/pdf.ts` instead of importing `pdf-lib`/`pdfjs-dist`
somewhere else. The unit test `tests/unit/services/pdf-test.ts` checks every method name
(`'mergeDocs' in service`) and tests `countPages` against the fixture
`public/assets/statement-key.pdf` (2 pages). Add the new method name and a case there.
Tests run in CI, not locally.

pdf-lib basics for new methods (pdf-lib 1.17 API):

```ts
import { PDFDocument, PageSizes, StandardFonts, rgb } from 'pdf-lib';

async function titledCopy(source: PDFDocument, title: string): Promise<string> {
  const doc = await PDFDocument.create();
  const page = doc.addPage(PageSizes.Letter); // addPage() with no arg is A4
  const font = await doc.embedFont(StandardFonts.Helvetica);
  page.drawText(title, {
    x: 16,
    y: page.getHeight() - 32,
    size: 12,
    font,
    color: rgb(0, 0, 0),
  });
  const copied = await doc.copyPages(source, source.getPageIndices());
  copied.forEach((p) => doc.addPage(p));
  return doc.saveAsBase64({ dataUri: true });
}
```

## Gotchas

- **Coordinates start at the bottom left.** `y` counts up from the bottom of the page,
  which is why the service uses `page.getHeight() - …`.
- **Standard fonts are WinAnsi only.** `drawText` with a standard font throws on
  characters it can't encode (emoji, many non-Latin scripts). Clean up user-entered text
  before you put it in `addTextToDoc`.
- **`exportDoc` returns a data URI**, not bytes. It goes straight into
  `download(data, name)`; don't wrap it in a `Blob` again.
- **Large merges run in the browser.** `downloadDocs` loads every file into memory one
  after another. Keep bundles to one record's files.
