---
name: deep-object-diff
description: deep-object-diff 1.1 in A3 Cloud Functions — the six onDocumentUpdated triggers (agencies, clients, contracts, enrollments, users, user-secrets) that serialize before/after, diff(after, before), strip undefined, gate on TRACKED_ATTRIBUTES, and write an events audit record or notify admins
version: 0.2.0
---

# deep-object-diff in A3

Backend only (`functions/package.json`: `deep-object-diff` ^1.1.9). Imported in exactly six
files, all `onDocumentUpdated` triggers:

| File | Export | Tracked attributes | Side effect |
|------|--------|--------------------|-------------|
| `firestore/agencies/update.ts` | `createEvent` | `payeeAddress` | `events` record |
| `firestore/clients/update.ts` | `createEvent` | names, `medicareNumber`, Part A/B dates, `emails`, `phones`, `addresses`, `isArchived` | `events` record ("archived"/"unarchived" verb when `isArchived` changed) |
| `firestore/contracts/update.ts` | `createEvent` | `modifiedAt` (= record every change) | `events` record |
| `firestore/enrollments/update.ts` | `createEvent` | `modifiedAt` (= record every change) | `events` record |
| `firestore/users/update.ts` | `createEvent` | `npn`, addresses, names, business fields, `email`, `isArchived`, TMA contracting/training fields | `events` record + admin notifications |
| `firestore/user-secrets/update.ts` | `createAdminNotifications` | SSN and bank fields, `checkURL` | admin notifications only — the diff is never stored |

## The pattern (copy it exactly)

```ts
import { diff } from 'deep-object-diff';
import { FieldValue, type QueryDocumentSnapshot, getFirestore } from 'firebase-admin/firestore';
import { type Change, onDocumentUpdated } from 'firebase-functions/v2/firestore';
import type ClientModel from '../../models/client.js';
import EventModel from '../../models/event.js';
import converter from '../../utils/converter.js';
import deleteUndefinedProperties from '../../utils/delete-undefined-properties.js';
import serialize from '../../utils/serialize.js';

export const createEvent = onDocumentUpdated('clients/{client}', async ({ data }) => {
  const TRACKED_ATTRIBUTES: (keyof ClientModel)[] = ['firstName', 'lastName', 'isArchived' /* … */];

  const { before, after } = data as Change<QueryDocumentSnapshot<ClientModel, ClientModel>>;
  const previousClient = before.data();
  const client = after.data();

  // Timestamps → strings, references → ids, so diff compares values, not object identity
  const serializedPreviousClient = await serialize(previousClient, { dateFormat: 'string' });
  const serializedClient = await serialize(client, { dateFormat: 'string' });

  const result = diff(serializedClient, serializedPreviousClient) as Record<string, unknown>;
  deleteUndefinedProperties(result);

  if (!TRACKED_ATTRIBUTES.some((attr) => attr in result)) {
    return;
  }

  await getFirestore()
    .collection('events')
    .withConverter(converter(EventModel))
    .add({
      createdAt: FieldValue.serverTimestamp(),
      createdBy: client.modifiedBy,
      agency: null, carrier: null, contract: null, enrollment: null, license: null,
      message: null, notification: null, statement: null, ticketMessage: null, user: null,
      client: after.ref,
      isChange: true,
      description: `A contact named … was updated`,
      content: result,
    });
});
```
(`functions/src/firestore/clients/update.ts`; the real file builds the name and verb.)

## What the argument order means

`diff(lhs, rhs)` returns, for every changed path, the **rhs** value; keys only in `lhs` come back
as `undefined`; keys only in `rhs` come back with their rhs value. A3 passes
`diff(after, before)`, so:

- `content` holds the **previous** values of changed fields.
- A field that is new on `after` (absent before) yields `undefined`, which
  `deleteUndefinedProperties` (`utils/delete-undefined-properties.ts`, recursive) then removes —
  so a first-time value doesn't count as a tracked change. `user-secrets/update.ts` skips
  `deleteUndefinedProperties`, so there a newly-set field does trigger the notification.
- Nested objects/arrays diff recursively: a changed `addresses[1].city` appears as
  `{ addresses: { 1: { city: '<old>' } } }`, and `'addresses' in result` is true.
- The result object has a null prototype; use `key in result`, not `result.hasOwnProperty`.

## Rules

- Always `serialize(...)` both sides first (`utils/serialize.ts`); raw Firestore `Timestamp` and
  `DocumentReference` objects never compare equal across snapshots.
- Keep `TRACKED_ATTRIBUTES` typed as `(keyof Model)[]`. Use `['modifiedAt']` only when every
  edit should be recorded.
- Never put secret fields into `events.content` (follow `user-secrets/update.ts`: notify only).
- Fill every `EventModel` reference with `null` except the subject's (copy the list from an
  existing `createEvent`). There is no `activities` collection.
- For "did field X change?" outside an audit trail, a direct comparison or `utils/deep-equal.ts`
  is simpler than a diff (see `firestore/clients/write.ts` `normalizeFields`).

The library also exports `addedDiff`, `deletedDiff`, `updatedDiff` and `detailedDiff`; A3 uses
none of them.

Docs: https://github.com/mattphillips/deep-object-diff
