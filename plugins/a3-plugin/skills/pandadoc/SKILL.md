---
name: pandadoc
description: PandaDoc in A3 — embedded PandaDoc forms (W-9, code of conduct, TMA agent agreement…) in the EditorsPandadocForm iframe with metadata.user, pandadoc-node-client 6 wrapped by functions/src/utils/pandadoc.ts, admin pandadocDocuments/Forms/Templates createHttpApp endpoints loaded as pandadoc/* Ember models, and the https_pandadoc_notify webhook that turns document.completed into a "Completed W-9" admin notification
version: 0.2.0
---

# PandaDoc in A3

Agents sign PandaDoc **forms** embedded in A3; admins browse the resulting **documents**,
forms and templates. There is no deal/CRM sync and no template-settings sync.

| File | Role |
|------|------|
| `functions/src/utils/pandadoc.ts` | `createConfiguration({ authMethods: { apiKey: \`API-Key ${process.env.PANDADOC_API_KEY!}\` } })` from `pandadoc-node-client` — pass it to `new DocumentsApi(pandadoc)`, `FormsApi`, `TemplatesApi` |
| `functions/src/https/pandadoc/documents.ts` | `pandadocDocuments`: `POST /` (admin; create from template, `tags = [user]`), `GET /` (admin or `?user=<self>`; `listDocuments` filtered by `metadata_user`, `form`, `status`), `GET /:id` (admin), `GET /:id/download` (admin; PDF bytes + `Content-Disposition`) |
| `functions/src/https/pandadoc/forms.ts` | `pandadocForms`: `GET /` (admin), each form linked to `/pandadocDocuments?form=<id>` |
| `functions/src/https/pandadoc/templates.ts` | `pandadocTemplates`: `GET /`, `GET /:id` (admin) |
| `functions/src/https/pandadoc/notify.ts` | `https_pandadoc_notify` webhook |
| `app/components/editors/pandadoc/form.gts` | `EditorsPandadocForm` iframe embed |
| `app/models/pandadoc/{document,form,template}.ts`, `app/adapters/pandadoc.ts` (+ `pandadoc/document.ts` with `download()`), `app/serializers/pandadoc.ts` | Frontend data layer (FirebaseAdapter + JSON:API serializer) |

`pandadoc-node-client` ^6 is in both `functions/package.json` and the root `package.json` (the
frontend uses it for types in `app/models/pandadoc/document.ts`). Env: `PANDADOC_API_KEY` only.

## Embedded forms — `EditorsPandadocForm`

```gts
<EditorsPandadocForm
  @id={{config.pandaDoc.forms.w9NewAgents}}
  @user={{@user}}
  @fields={{hash name=@user.standardFullName businessName=@user.businessName …}}
  @onComplete={{this.setW9NewAgentsForm}}
/>
```
(`app/components/contracting-form.gts`; `setW9NewAgentsForm(documentID)` stores the id on
`user.w9NewAgentsForm` and saves.)

- Args: `id`, `user?`, `fields?`, `onLoad?`, `onStart?`, `onComplete?(documentID)`, `onError?`.
- Builds the iframe URL: legacy hyphenated-UUID ids use `https://eform.pandadoc.com/?eform=`,
  current 22-character ids use `https://form.pandadoc.com/form/` (`LEGACY_ID` regex).
- Query params are JSON + `encodeURIComponent`: `recipients` (role **`Form signer`** must match
  the PandaDoc recipient name), `metadata: { user: <uid> }`, prefilled `fields` (empty values
  dropped).
- Listens to `postMessage` events from that iframe only: `loaded`, `started`, `completed`,
  `exception`.
- Form ids live in `config.pandaDoc.forms` (`config/environment.js`): `w9NewAgents`,
  `w9ExistingAgents`, `representingAgent`, `commissionAdvance`, `codeOfConduct`,
  `trustedProgram`, `tmaAgentAgreement`, `tmaTrainingAttestation`.
- Used by `contracting-form.gts`, `editors/website-order.gts`, `tma/onboarding.gts`,
  `tma/training/finished.gts`, `templates/authenticated/contracting/trusted-program.gts`,
  `templates/authenticated/settings/taxation.gts`.

`metadata.user` is what ties a signed document back to an A3 user: the documents list filters
on it and the webhook reads it.

## Webhook — `https_pandadoc_notify`

Raw `onRequest` (not `createHttpApp`). PandaDoc posts an array; the handler takes the first
item:

- `recipient_completed` → `addToAnalytics(data)` (reads document details; currently a no-op
  placeholder after its lookups).
- Anything whose `data.status !== 'document.completed'` → `200`.
- `document.completed` → loads `users/{metadata.user}` and notifies admins with
  `permission.isAdmin == true` and `preference.userSubmittedW9Notification == true`:
  "<First> <Last> Completed W-9" via `createMultipleNotifications(…, 'agent', userDoc.ref)`.
  Missing metadata/user → `NOT_ACCEPTABLE`.

**Webhook verification is a maintainer decision** (#2314, #2325). Don't change it unless that is
the task and any signing key is provisioned first.

## Adding a PandaDoc feature

- New form: add its id to `config.pandaDoc.forms`, embed `EditorsPandadocForm` with `@user` so
  `metadata.user` is set, and store the completed document id from `@onComplete` on the user
  doc (follow `contracting-form.gts`).
- New API call: add a route to the matching `https/pandadoc/*.ts` app, authorize from
  `res.locals.authUser`, use the SDK class with `pandadoc` config, respond JSON:API
  `{ data: { type: 'pandadoc/<model>', id, attributes } }`, `captureException` +
  `HttpStatus.NOT_ACCEPTABLE` on SDK errors (the existing convention).
- New webhook reaction: branch on `event` / `data.status` in `notify.ts`; keep it idempotent —
  PandaDoc can redeliver.

Docs: https://developers.pandadoc.com/reference/about
