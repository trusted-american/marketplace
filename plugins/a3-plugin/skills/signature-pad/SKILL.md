---
name: signature-pad
description: signature_pad v5 in A3 — the EditorsSignature component (app/components/editors/signature.gts) that captures a user's saved signature on a canvas and stores it as a PNG data URL in the signature model's url attribute in Firestore; API notes for the installed version
version: 0.2.0
---

# signature_pad in A3

`signature_pad` 5.x is used in **one place**, `app/components/editors/signature.gts`
(`EditorsSignature`). It lets a user draw a **saved signature** that belongs to their user
record. It is not used for enrollment forms, PandaDoc, or anything that ends up in Cloud
Storage.

## Data model

```ts
// app/models/signature.ts
export default class SignatureModel extends Model {
  @belongsTo<UserModel>('user', { async: true, inverse: 'signatures' })
  declare user: AsyncBelongsTo<UserModel>;

  @attr('string') declare name: string;
  @attr('string') declare url: string | null;   // PNG data URL from toDataURL()

  declare [Type]: 'signature';
}
```

- `url` holds the **`data:image/png;base64,…` string itself**, stored in the Firestore
  `signatures` document. Nothing is uploaded to Cloud Storage.
- `UserModel.signatures` is the `AsyncHasMany` the routes return.
- `firestore.rules` `match /signatures/{signature}`: only the owner (`isOwner('user', …)`)
  can create, update, or delete; admins can also read. Writes must use only the keys
  `['user', 'name', 'url']`. A new field needs a rules change too (see the
  `firestore-rules` skill) and an ability check in `app/abilities/signature.ts`.

Where signatures are managed:

| Route template | Who |
|---|---|
| `app/templates/authenticated/settings/signatures.gts` | The signed-in user (Settings → Signatures) |
| `app/templates/admin/users/user/contracting/signatures.gts` | Admin viewing a user's contracting tab |

Both use the usual list + modal editor pattern: `ListsSignature`
(`app/components/lists/signature.gts`, shows each one as `<img src={{signature.url}}>`)
and `ModalsEditor` wrapping `<EditorsSignature @model={{this.signature}} />`, with
`@notify`/`@confirm` save/delete actions on `models.signature.actions.*` keys. Note:
`message-signature` (email signature HTML) is a different model and doesn't use this
library.

## The component

`EditorsSignature` extends the shared `Editor<SignatureModel>` base
(`app/components/editors/-editor.gts`). It sets up the pad with an `ember-modifier`
function modifier on the canvas and writes the data URL to the model after every stroke:

```gts
import { modifier } from 'ember-modifier';
import SignaturePad from 'signature_pad';
import Editor from './-editor';
import type SignatureModel from 'a3/models/signature';

export default class EditorsSignature extends Editor<SignatureModel> {
  signaturePad?: SignaturePad;

  setup = modifier<{ Element: HTMLCanvasElement }>((element) => {
    const signaturePad = new SignaturePad(element);
    this.signaturePad = signaturePad;

    signaturePad.addEventListener('endStroke', () => {
      this.setUrl();
    });
  });

  undo = () => {
    if (!this.signaturePad) {
      return;
    }
    const data = this.signaturePad.toData();
    if (data.length) {
      data.pop();
      this.signaturePad.fromData(data);
      this.setUrl();
    }
  };

  clear = () => {
    this.signaturePad?.clear();
    this.setUrl();
  };

  private setUrl = () => {
    const { signaturePad } = this;
    if (!signaturePad) {
      return;
    }
    if (signaturePad.isEmpty()) {
      this.args.model.url = null;
    } else {
      const data = signaturePad.toDataURL();
      this.args.model.url = data;
    }
  };

  // <template> … see below
}
```

Template details that matter (see the file for the full template):

- The canvas only renders while `{{#if @model.isNew}}`. A saved signature can be renamed
  but not redrawn; to change the drawing, delete it and create a new one.
- The canvas has a fixed size in attributes (`width="700" height="200"`). It has
  `tw:cursor-crosshair tw:border tw:border-gray-200 tw:rounded-lg`, inside a
  `.signature-body tw:touch-none` wrapper so touch drawing doesn't scroll the page. A
  scoped `<style>` sets the canvas background to `var(--bs-body-bg)`.
- Clear and Undo are `buttonSet.button`s in a DS `ButtonSet`. Undo uses `faRotateLeft`.
  Labels come from `t "buttons.clear"` / `t "buttons.undo"`, and the prompt from
  `t "components.editors.signature.signBelow"` ("Sign Below").
- The name field is a DS `FormInput` bound to `@model.name` with `data-test-name`. The
  canvas has `data-test-url`.

## signature_pad 5 API (installed 5.1.x)

```ts
import SignaturePad, { type PointGroup } from 'signature_pad';

async function demo(canvas: HTMLCanvasElement, groups: PointGroup[], url: string) {
  const pad = new SignaturePad(canvas, {
    penColor: 'black', // default
    backgroundColor: 'rgba(0,0,0,0)', // default: transparent
    // also: minWidth, maxWidth, dotSize, minDistance, throttle,
    // velocityFilterWeight, compositeOperation, canvasContextOptions
  });

  pad.toDataURL(); // PNG data URL (default type)
  pad.toDataURL('image/jpeg', 0.8); // JPEG + quality
  pad.toDataURL('image/svg+xml'); // SVG data URL
  pad.toSVG(); // SVG markup string
  pad.toData(); // PointGroup[] (the strokes)
  pad.fromData(groups, { clear: true }); // redraw from strokes
  await pad.fromDataURL(url); // draw an image (returns a Promise)
  pad.clear();
  pad.isEmpty();
  pad.off(); // stop listening for input
  pad.on(); // listen again
  pad.redraw();
}
```

Events are DOM-style: `pad.addEventListener(name, listener)` with `'beginStroke'`,
`'endStroke'`, `'beforeUpdateStroke'`, `'afterUpdateStroke'`. There are no `onBegin`/`onEnd`
options in v5.

## Gotchas

- **Background is transparent by default.** A3 saves a transparent PNG and displays it on
  the page background. Set `backgroundColor` if the image will be placed somewhere that
  needs a solid fill (JPEG export, PDFs).
- **Set the canvas size with attributes, not CSS.** If CSS scales the canvas, strokes
  are offset from the pointer. A3 sets fixed `width`/`height` attributes and doesn't
  rescale for devicePixelRatio. If you add DPR scaling, call `clear()`/`fromData()` after
  resizing, because resizing a canvas wipes it.
- **A loaded image is not strokes.** `fromDataURL()` sets `isEmpty()` to `false` but adds
  nothing to `toData()`. `fromData(groups)` clears by default (`{ clear: true }`), so A3's
  undo (`toData().pop()` + `fromData()`) would erase a preloaded image. A3 never preloads
  one, because the canvas only renders for new records. Use `redraw()` if you need to keep
  it.
- **The image is stored inline.** The data URL lives in the Firestore doc, and Firestore
  docs are capped at 1 MiB. Keep that in mind before you raise the canvas size, export at
  high DPR, or switch to SVG with embedded data.
- **Testing**: `tests/integration/components/editors/signature-test.gts` renders the
  editor with `store.createRecord<SignatureModel>('signature', {})` and asserts "Sign
  Below". Drawing isn't simulated. CI runs the tests.
