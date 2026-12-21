---
description: Standalone Cloud Function specialist — create Firebase/GCP Cloud Functions for A3
argument-hint: <function-description-or-question>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /function Command

Standalone entry point for the function-writer specialist. Use this for backend Cloud Function tasks.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: New function, modify existing, or backend advice
2. **Investigate A3**: Read similar functions in `functions/src/`
3. **Ask clarifying questions** (only what the request leaves open):
   - What kind? `onCall` callable (default for request/response), Firestore trigger
     (create/update/write/delete), `onSchedule` job, `createHttpApp` REST app (only for an
     Ember Data model), or webhook receiver
   - Which collection (camelCase, e.g. `enrollmentNotes`) or callable area?
   - What side effects? (`events` audit record, notification, email via `messages`, Algolia
     sync, external API)
   - Which third parties? (Stripe, Mailgun, PandaDoc, Algolia, Zoho Campaigns, MediZues, OpenAI)
   - Duplicate delivery: what must not happen twice? (triggers are at-least-once)
4. **Spawn function-writer agent** with full context — it registers the function in
   `functions/src/index.ts` and adds a mocha test registered in `functions/src/tests/index.ts`
5. **Self-review**: auth from `users/{uid}.permission`, error handling (`captureException` +
   `HttpsError`/`HttpStatus`), idempotency, env vars referenced by name only (never copy values
   from `functions/.env*`)
6. **Deliver**: Present function code to user. Deploys are human-run (GitHub release →
   `deploy.yml`); never deploy or publish a release

## When to Escalate

If the function needs frontend changes, new models, or permission updates, suggest `/orchestrate`.

## Context Discipline

- Never read a whole file to learn a convention. `grep -n` for the symbol, then `sed -n 'A,Bp'`
  for the ~40 lines around it.
- Open at most **2** reference files. If two examples agree, stop looking.
- Load a skill only when the task needs it. Never preload.
- Spawn helper agents only when the task genuinely crosses into their layer.

## Verification Policy

- Lint is opt-in. Resolve in order: `--lint`/`--no-lint` → `lint:` in
  `.claude/a3-plugin.local.md` at the A3 repo root → default **off**.
  When enabled, run the configured `lint_command` (default `pnpm lint`) once and report
  failures; otherwise skip it.
- NEVER run tests, builds, type-checks, or emulators locally — no `pnpm test:functions`,
  `ember test`, `ember-tsc` (beyond the opt-in lint), `pnpm build`, `firebase emulators:*`, `tsc`.
- Tests are written, not run. CI's `Test (Functions)` job compiles `functions/` and runs the
  mocha suite on a **ready-for-review** PR (A3's CI skips drafts); read it with `gh pr checks`
  / `gh run view`. Never verify locally.
