---
description: Standalone A3 test specialist — create QUnit acceptance, integration, and unit tests, and mocha Cloud Functions / Firestore rules tests
argument-hint: <test-description-or-question>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /test Command

Standalone entry point for the test-writer specialist. Use this for testing tasks.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: New tests, improve coverage, or testing advice
2. **Read the code being tested**: its `data-test-*` hooks, ability getters, route URL, or function export
3. **Investigate A3**: Read the sibling test at the mirrored path (`tests/…` or `functions/src/tests/…`) and
   the helpers in `tests/helpers/` before writing new ones
4. **Ask clarifying questions**:
   - What type of test? (acceptance, integration, unit, functions, rules)
   - What specific scenarios to cover?
   - Which personas matter? (admin with the permission flag, admin without it, non-admin agent)
   - What data must be seeded, and does an existing helper seed it?
5. **Spawn test-writer agent** with full context
6. **Self-review**: Check test completeness and conventions (`templates/qunit-test.md`, `qunit-testing` skill)
7. **Deliver**: Present the test code and say which CI job runs it

## Test Type Guide

| If testing... | Test type | File |
|--------------|-----------|------|
| Full user flow (visit page, interact, verify) | Acceptance | `tests/acceptance/<route path>-test.ts` |
| Who may open a page | Acceptance (`… \| access` module) | same file |
| Component rendering and interaction | Integration | `tests/integration/components/<path>-test.gts` |
| Model validation and getters | Unit | `tests/unit/models/<name>-test.ts` |
| Ability permissions (per persona) | Unit | `tests/unit/abilities/<name>-test.ts` |
| Service / utility logic | Unit | `tests/unit/{services,utils}/<name>-test.ts` |
| Route hooks / serializers / transforms | Unit | `tests/unit/{routes,serializers,transforms}/…` |
| Firestore trigger, callable, scheduled function | Functions (mocha) | `functions/src/tests/{firestore,https,pubsub}/…-test.ts` + import in `functions/src/tests/index.ts` |
| `firestore.rules` | Rules (mocha) | `functions/src/tests/rules/<collection>-test.ts` + import in `index.ts` |

## Which CI job runs it

| Test | Job |
|------|-----|
| `Unit \| …`, `Integration \| …` | Test (unit + integration) |
| `Acceptance \| tma…` | Test (tma (acceptance)) |
| `Acceptance \| admin…` | Test (admin (acceptance)) |
| `Acceptance \| authenticated…` | Test (agent (acceptance)) |
| any other `Acceptance \| …` | Test (other (acceptance)) |
| `functions/src/tests/**` | Test (Functions) |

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
- NEVER run tests, builds, type-checks, or emulators locally — no `ember test`, `pnpm test*`, `ember-tsc` (beyond the opt-in lint),
  `pnpm build`, `firebase emulators:*`, `tsc`.
- Tests are written, not run. To verify them, push a branch, open a **ready-for-review** PR (A3's CI
  skips draft PRs entirely), and read CI (`gh pr checks`, `gh run view --log-failed`). Never verify locally.
