## Local emulator

Agents don't start emulators (plugin policy — CI verifies). This page exists so you can read
URLs, ports and scripts correctly when writing code and tests.

### Ports (`firebase.json`, `singleProjectMode: true`)

| Emulator | Port |
|----------|------|
| Functions | **5002** |
| Firestore | 8080 |
| Auth | 9099 |
| Realtime Database | 9000 |
| Pub/Sub | 8085 |
| Storage | 9199 |
| UI | enabled (default port) |

### Projects

- Dev and CI emulators run as **`demo-project`** with data imported from `./emulator-data`
  (root `package.json` `start`, `start:load`, `test:app`, `test:functions`).
- Firestore rules tests use a separate id, **`demo-rules`** (`functions/src/tests/rules/setup.ts`),
  so they never touch the seeded `demo-project` data.
- Production is `taia-brokers-prod`; there is no staging project.

### Scripts developers use

| Script (root `package.json`) | What it does |
|------------------------------|--------------|
| `pnpm start` | Emulators (`--project demo-project --import=./emulator-data`) + Vite + `functions` `build:watch`, with `FUNCTIONS_DISCOVERY_TIMEOUT=60` |
| `pnpm start:load` | Same, plus `--export-on-exit=./emulator-data` |
| `pnpm start:stripe` | `stripe listen --forward-to localhost:5002/demo-project/us-central1/stripeEvents` with an explicit `--events` list |
| `pnpm test:functions` | `firebase emulators:exec … "cd functions && pnpm test"` |

`start:stripe` forwards only `checkout.session.completed`, `customer.subscription.created`,
`customer.subscription.updated`, `customer.subscription.deleted`, `invoice.paid`,
`invoice.payment_failed`, `setup_intent.succeeded`, `account.updated` — not the
`charge.dispute.created` and `charge.refunded` cases `https/stripe/events.ts` also handles.
Add an event there if you add a handler that must be exercised locally.

### URLs

- HTTP functions: `http://localhost:5002/demo-project/us-central1/<exportName>/<path>`, e.g.
  `…/stripeCustomers/cus_123`. The frontend builds the same from
  `config['ember-cloud-firestore-adapter'].functions.emulator` in `app/adapters/firebase.ts`.
- Grouped triggers appear as `<group>-<export>` in the emulator UI/logs.
- Code can detect the emulator with `process.env.FUNCTIONS_EMULATOR === 'true'` — `index.ts`
  uses it only to disable Sentry. Don't add emulator-only branches around business logic; stub
  the third party in tests instead (`tests/utils/mailgun-stub.ts`, `stub(...)`).

### Emulator config values

`functions/.env.local` supplies emulator values for every key in `.env.default` (see
`03-configuration-and-env.md`). Seed data lives in `emulator-data/` — tests rely on some seeded
ids (copy the ids an existing test uses rather than inventing one), so don't assume an empty database.
