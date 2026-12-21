---
description: Standalone model specialist — create or change WarpDrive models (BaseModel/FileModel/NoteModel), serializers and Firestore document shapes for A3, paired with abilities and rules
argument-hint: <model-description-or-question>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /model Command

Standalone entry point for the model-writer specialist. Use this for data layer tasks.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: a new model, a change to an existing one, or data-layer advice.
2. **Read the bases**: `app/models/base.ts` and `app/models/-model.ts` (grep, then `sed -n`).
3. **Investigate A3**: `grep -n` for 1-2 similar models (`knowledge-hub-category.ts` for a
   simple collection; `client-file.ts` / `contract-note.ts` for companions) and read only
   the relevant range.
4. **Ask clarifying questions** only where the answer can't be derived:
   - What fields and types? Which are nullable? Which are written only by Cloud Functions
     triggers (those become `serialize: false`)?
   - Which relationships to existing models, and what is the inverse property on each side?
   - Does it need `-file` and/or `-note` companion models?
   - Who may read and write it (needed for the ability and rules)?
   - Is it backed by Firestore (the default) or by a Cloud Function / third-party REST API?

   Don't ask for the collection name or the id format. Both are derived from the model
   name (`camelize(pluralize())`, `<4-char prefix>_<auto-id>`).
5. **Spawn the model-writer agent** with the answers, the sibling paths and `templates/model.md`.
6. **Pair it with access control**: a new Firestore model, or a new attribute on one, needs
   a `firestore.rules` change, because every save sends every attribute. Spawn the
   ability-writer in the same change (ability, rules block, storage block for file models,
   rules test, ability test), or suggest `/ability`.
7. **Self-review**: imports from `@warp-drive/legacy/model`, the right base class, generics
   with `async: true`, camelCase inverses, `declare [Type]`, no subcollections, and rules
   allowlists covering every attribute.
8. **Deliver**: present the model, companion models, tests and any serializer (only for
   `serialize: false` fields).

## When to Escalate

If the model also needs Cloud Function triggers, new routes or UI, suggest `/orchestrate`.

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
- Never deploy. Rules, indexes and functions go live only through a human-published release.
