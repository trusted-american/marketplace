---
description: Standalone ability & security specialist — ember-can abilities with the matching firestore.rules / storage.rules blocks, rules tests and ability tests for A3
argument-hint: <ability-description-or-question>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /ability Command

Standalone entry point for the ability-writer specialist. Use this for permission and security rule tasks.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: new permissions, a change to existing ones, or security advice.
2. **Read the bases**: `app/abilities/-ability.ts` and `app/abilities/base.ts`, plus one
   sibling ability (`knowledge-hub-category.ts` for admin-managed, `license.ts` for
   owner-scoped) and its `match /<camelPlural>/` block in `firestore.rules`.
3. **Ask clarifying questions**:
   - Which model or collection?
   - Who may create, read, update and delete it? Use roles A3 has: admin, admin with a given
     `canXxx` flag, owner (`user` field), agency or group associate, any enabled agent,
     signed-out.
   - Is there an existing `PermissionModel` flag to reuse, or does it need a new one? A new
     flag touches `app/models/permission.ts`, `functions/src/models/permission.ts`,
     `app/components/editors/permission.gts` and `app/components/panes/permission.gts`.
   - Does the model upload files (`FileModel`)? If so, add a `storage.rules` block.
4. **Spawn the ability-writer agent** with the answers, the sibling paths and
   `templates/ability.md`.
5. **Always ship the full set together**:
   - the ability (`app/abilities/<model-name>.ts`)
   - the `firestore.rules` block
   - the `storage.rules` block (file models only)
   - a rules test in `functions/src/tests/rules/`, imported in `functions/src/tests/index.ts`
   - `tests/unit/abilities/<model-name>-test.ts`
6. **Self-review**: cross-check every ability getter against its rule for each role. Check
   that the allowlists cover every model attribute, that only real rules helpers are used
   (there is no `isAuthenticated()` or `isSuper()`), and that agent list queries are
   provable by the read rule.
7. **Deliver**: present the ability, the rule changes and the tests.

## Security Warning

The rules are the security boundary. An ability only hides UI. **Never** change an ability
without the matching rules change: a rule looser than the ability is open to anyone calling
Firestore directly, and a rule stricter than the ability breaks the UI.

Removing a field or collection follows `docs/legacy/README.md`: keep the old key allowed for
one release and add a legacy page.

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
  skips draft PRs entirely), and read CI (`gh pr checks`, `gh run view`). Rules tests run in
  the "Test (Functions)" job. Never verify locally.
- Never deploy rules. They go live only through a human-published release.
