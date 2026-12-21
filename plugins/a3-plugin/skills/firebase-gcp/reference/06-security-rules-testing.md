## Security Rules Testing in A3

Firestore rules are tested with `@firebase/rules-unit-testing` 4 plus the modular `firebase`
web SDK, inside the functions mocha suite. Rule syntax and A3's helper functions
(`isAdmin`, `hasPermission`, `isOwner`, `baseCreate`, …) are covered in the `firestore-rules`
skill; this file is only about the test harness.

Plugin policy: write the tests, never run them locally. CI's "Test (Functions)" job runs
`pnpm test:functions` (`firebase emulators:exec --project demo-project … "cd functions && pnpm test"`;
`pnpm test` = `tsc && mocha "lib/tests"`).

### Layout

```
functions/src/tests/
├── index.ts               # imports every test file — register new ones here
└── rules/
    ├── setup.ts           # shared harness (below)
    ├── clients-test.ts    # one file per collection or feature
    ├── contracts-test.ts
    ├── users-test.ts
    └── …                  # carrier-levels, client-forms, client-merges, enrollments,
                           # groups, knowledge-hub, organizations, tickets, tma-referrals
```

A new `rules/<name>-test.ts` does nothing until `import './rules/<name>-test.js';` is added
to `functions/src/tests/index.ts` (keep the `.js` suffix — ESM/NodeNext).

### The harness — `functions/src/tests/rules/setup.ts`

- `PROJECT_ID = 'demo-rules'` — its own project id, so rules tests never see or leak into the
  seeded `demo-project` data other tests use.
- `rulesEnv()` lazily calls `initializeTestEnvironment({ projectId: PROJECT_ID, firestore: { rules, host: '127.0.0.1', port: 8080 } })`,
  reading the real repo-root `firestore.rules` (resolved from the compiled location
  `functions/lib/tests/rules/`). A global mocha `after` hook calls `cleanup()`.
- `setLogLevel('silent')` hides the gRPC noise from denied requests.

Exports:

| Export | Use |
|---|---|
| `seed(fn)` | Run `fn(db)` with rules disabled (`withSecurityRulesDisabled`) to create fixtures |
| `seedUser(uid, { permission?, isEnabled?, agency?, status? })` | Writes `users/{uid}` — the rules read it on every authenticated request. Defaults: `isEnabled: true`, `permission: { isAdmin: false }` |
| `as(uid)` | Modular `Firestore` acting as `uid`, subject to the rules |
| `anonymous()` | Modular `Firestore` with no auth |
| `uniq(prefix)` | Unique ids so tests don't collide |
| `baseCreate(db, uid)` / `baseCreateAnonymous()` / `baseUpdate(db, uid)` | The base fields `baseCreate()` / `baseCreateAnonymous()` / `baseUpdate()` in the rules demand (`serverTimestamp()` + `createdBy`/`modifiedBy` refs) |
| `storedBase(db, uid)` | Base fields as an already-stored doc carries them (fixed `Timestamp`) |

Users are distinguished by the **`permission` map on their user doc**, not by token claims —
A3 rules never read `request.auth.token.*` beyond `request.auth.uid`.

### Example (trimmed from `tests/rules/clients-test.ts`)

```typescript
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing';
import { doc, setDoc } from 'firebase/firestore';
import { as, baseCreate, seedUser, uniq } from './setup.js';

describe('Rules | clients', function () {
  this.timeout(20000);

  const admin = uniq('admin');
  const clerk = uniq('clerk');
  const agent = uniq('agent');

  before(async function () {
    await seedUser(admin, {
      permission: { isAdmin: true, canCreateClient: true, canReadClient: true },
    });
    await seedUser(clerk, { permission: { isAdmin: true } });
    await seedUser(agent);
  });

  it('allows an admin with canCreateClient', async function () {
    const db = await as(admin);
    await assertSucceeds(
      setDoc(doc(db, 'clients', uniq('cli')), {
        ...baseCreate(db, admin),
        ...client(doc(db, 'users', agent)), // full valid() payload, defined in the test file
      }),
    );
  });

  it('denies an admin without canCreateClient', async function () {
    const db = await as(clerk);
    await assertFails(
      setDoc(doc(db, 'clients', uniq('cli')), {
        ...baseCreate(db, clerk),
        ...client(doc(db, 'users', agent)),
      }),
    );
  });
});
```

Conventions from the existing files:

- `describe('Rules | <collection>', …)`, nested `describe('create' | 'read' | 'update' | 'delete')`,
  `it('allows …')` / `it('denies …')`.
- Write a payload builder that returns **every** key `valid()` / `hasKeys()` demands; the
  rules reject extra or missing keys.
- Seed related docs (agencies, groups, forms) with `seed(async (db) => setDoc(...))`; when a
  rule compares stored paths (e.g. `isGroupMember`), every referenced slot must exist even
  if `null`.
- Cover both the allowed and the denied side of each new condition, including the
  `hasPermission('canX')` flag, ownership (`user` ref), and anonymous access where the rule
  allows `baseCreateAnonymous()`.

`storage.rules` and `database.rules.json` have no unit tests today.
