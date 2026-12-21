---
name: ember-file-upload
description: File uploads in A3. A DS FormFileInput or FormFileDropzone puts a File on a model attr, then the model's save() calls uploadFile(record, attr, path, { storePath }) from app/models/file.ts to write it to Cloud Storage. Covers FileModel subclasses and storesPath for PHI, storage-file reads, the selectFiles test helper, and what ember-file-upload 9.5 actually exports
version: 0.2.0
---

# File uploads in A3

A3 does **not** use ember-file-upload's queue or HTTP upload. The flow is:

1. A DS input (`FormFileInput` or `FormFileDropzone`) hands you a native `File`.
2. You put that `File` on a model attribute (typed `string | File`), or create a file record with it.
3. The model's `save()` calls `uploadFile()` from `app/models/file.ts`. It uploads with the Firebase Storage SDK (`uploadBytes`) and replaces the `File` with a string before the Firestore save.

`ember-file-upload` 9.5 is reached only through the design system's `FormFileDropzone` and the `selectFiles` test helper. Its v9 package exports `Queue`, `UploadFile`, `FileQueueService`, `FileSource`, `FileState`, `DEFAULT_QUEUE`, and `uploadHandler` from the root, and the `FileDropzone` component and `fileQueue` helper by path. There is no `FileUpload` component and no `file-upload` path, and A3 code never imports any of these.

## Inputs (design system)

```ts
import { FormFileDropzone, FormFileInput } from '@trusted-american/ember';
```

| Component | Args | Use |
|---|---|---|
| `FormFileInput` | `FormInputArgs` (`@label`, `@id`, `@requiredLabel`, …) + `@onChange: (file: File) => void`. Element is the `<input type=file>`, so `accept="image/*"` etc. go on as attributes | One file into one attr. Plain `<input>`, no ember-file-upload |
| `FormFileDropzone` | `@titleLabel`, `@subtitleLabel`, `@activeTitleLabel` (required), `@onCreate: (file: File) => void`, `@accept?`, `@multiple?` (defaults to multiple) | Drag-drop many files. Wraps ember-file-upload's `FileDropzone` + `fileQueue` and calls `@onCreate` once per file |

### Single file on a record attr

The model (`app/models/brand.ts`):

```ts
import { waitFor } from '@ember/test-waiters';
import { tracked } from '@glimmer/tracking';
import { attr } from '@warp-drive/legacy/model';
import Model from './-model';
import { deleteFile, uploadFile } from './file';

export default class BrandModel extends Model {
  @attr('string') declare logoURL: string | File;

  @tracked isUploading = false;

  get isSaving(): boolean {
    return super.isSaving || this.isUploading;
  }

  @waitFor
  override async save() {
    this.isUploading = true;
    await uploadFile(this, 'logoURL', 'logo');
    this.isUploading = false;
    return super.save();
  }

  @waitFor
  override async destroyRecord() {
    this.isUploading = true;
    await deleteFile(this, 'logoURL');
    this.isUploading = false;
    return super.destroyRecord();
  }
}
```

The editor (`app/components/editors/brand.gts`):

```gts
<FormFileInput
  @label={{t "models.brand.attrs.logoURL"}}
  @id="logoURL"
  @isRequired={{true}}
  @requiredLabel={{t "buttons.required"}}
  @onChange={{fn (mut @model.logoURL)}}
  accept="image/*"
  data-test-logo-url
/>
```

The same shape appears in `carrier.ts`, `marketing-event.ts`, `quote.ts`, `producer.ts`, `medicare-kit-order.ts`, and others. Grep `uploadFile(this` in `app/models/`.

### Many files as child records

`app/components/multi-editors/file.gts` (`MultiEditorsFile`) renders `FormFileDropzone` plus the list of existing files. Its `@onCreate` creates a child `FileModel` record with the `File` as `url`. From `app/components/editors/enrollment.gts`:

```ts
createFile = async (file: File) => {
  (await this.args.model.files).createRecord({ url: file, name: file.name, isOriginal: !this.args.isAdmin });
};
```

The controller saves the parent first, then each file. Each `FileModel.save()` uploads itself. From `app/controllers/admin/enrollments/new.ts`:

```ts
await enrollment.save();
await Promise.all((await enrollment.files).map((file) => file.save()));
```

## `uploadFile` / `deleteFile` (`app/models/file.ts`)

```ts
uploadFile<T extends Model>(record: T, attr: keyof T & string, path: string, options?: { storePath?: boolean }): Promise<UploadResult | null>
deleteFile<T extends Model>(record: T, attr: keyof T, removePreviousValue?: boolean): Promise<void>
```

- If the attr isn't a `File` (null, or already a string from an earlier upload), `uploadFile` does nothing and returns `null`. Calling it on every save is therefore safe. A zero-byte or non-`File` object throws `'File is invalid'`.
- The object path is `<collection>/<record.id>/<path>`, built with the adapter's `buildCollectionName(record._modelName)`. The record needs an id before upload, and Firestore-adapter records get one at `createRecord`.
- The attr is overwritten with **either** a `getDownloadURL()` URL (default) **or**, with `{ storePath: true }`, the object's storage path.
- `deleteFile(record, attr, true)` deletes the *previous* value from `changedAttributes()`. Use it when a file is being replaced.

### `storePath` / `storesPath`: prefer it for new code

A download URL is a non-expiring bearer token that bypasses `storage.rules`. A stored path is read through the rules (see the header comment in `app/utils/storage-file.ts` and `docs/storage-token-migration.md`). `app/models/file.ts` says **"Prefer `storePath` for new callers."**

- `FileModel` (base class in `app/models/file.ts`, attrs `url`, `name`, `size`) has `protected storesPath = false` and passes it to `uploadFile`. Subclasses that carry PHI opt in with `protected override storesPath = true;`: `enrollment-file.ts`, `enrollment-log-row-file.ts`, `enrollment-log.ts`.
- New `FileModel` subclasses holding member or client data should set `storesPath = true`. New direct `uploadFile` callers should pass `{ storePath: true }`.
- Path-backed values must **not** be put in an `href`. Read them with `app/utils/storage-file.ts` (`isStoragePath`, `storageHref`, `storageBlob`, `storageBytes`, `downloadStorageFile`) or the `DownloadButton`/`DownloadLink` components (`app/components/download-*.gts`, built on `download-action.ts`). Legacy URL values pass through unchanged.
- Changing `storesPath` does not migrate existing documents.

## Folder drops

`FormFileDropzone` can't receive folders, because ember-file-upload reads `dataTransfer.files`. `app/components/enrollment-log-folder-dropzone.gts` does its own `webkitGetAsEntry()` walk and reuses the `form-file-dropzone` markup and class. Copy it if you need a folder upload.

## Testing

```ts
import { selectFiles } from 'ember-file-upload/test-support';

// FormFileDropzone (tests/acceptance/authenticated/enrollments/new-test.ts)
await selectFiles('input[type=file]', new File(['Ember Rules!'], 'file1.pdf'), new File(['Ember Rules!'], 'file2.txt'));
```

```ts
import { triggerEvent } from '@ember/test-helpers';

// FormFileInput (tests/acceptance/admin/marketing/resources-test.ts)
await triggerEvent('[data-test-preview-url]', 'change', { files: [new File(['Ember Rules!'], 'photo.png')] });
```

`ember-file-upload/test-support` also exports `dragAndDrop`, `dragEnter`, and `dragLeave`. Uploads go to the Storage emulator in tests, so don't stub `uploadFile`.
