---
description: Standalone integration specialist — analyze and fix cross-concern integration issues in A3
argument-hint: <integration-question-or-issue>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /integration Command

Standalone entry point for the integration-specialist. Use this to trace data flows, debug connection issues, or verify cross-concern wiring in A3.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: Integration debugging, verification, or analysis
2. **Trace the full data flow**: From user action through every layer to Firestore and back
3. **Ask clarifying questions**:
   - What feature or flow is having issues?
   - What's the expected behavior vs actual behavior?
   - Which layers are involved? (frontend, backend, third-party)
4. **Spawn integration-specialist agent** with full context
5. **Map all integration points** for the feature:
   - Model ↔ Adapter ↔ Serializer ↔ Firestore
   - Route ↔ Template ↔ Component
   - Ability ↔ Firestore Rules
   - Cloud Function ↔ Frontend
   - Third-party service flows
6. **Identify disconnects** or potential failure points
7. **Deliver**: Present integration map and findings/fixes to user

## Common Integration Issues in A3

- **Stale list**: a record saves but the list doesn't show it — A3 queries aren't realtime, so
  the action must refresh the query (`await this.model.agencies.update()`) or the route
- **Permission mismatch**: Ability allows but Firestore rule denies (or vice versa)
- **Type mismatch**: Serializer transforms data differently than model expects
- **Missing index**: a new `where` + `orderBy` query on different fields fails without a `firestore.indexes.json`
  entry
- **Wrong function name**: `httpsCallable` name or builder resource path doesn't match the
  export in `functions/src/index.ts`
- **Missing trigger**: Firestore document created but no trigger fires (path mismatch)
- **Infinite loop**: Trigger updates a document that triggers another trigger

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
- NEVER run tests, builds, type-checks, or emulators locally — no `ember test`, `ember-tsc` (beyond the opt-in lint),
  `pnpm build`, `firebase emulators:*`, `tsc`.
- Tests are written, not run. To verify them, push a branch, open a **ready-for-review** PR (A3's CI
  skips draft PRs entirely), and read CI (`gh pr checks`, `gh run view`). Never verify locally.
