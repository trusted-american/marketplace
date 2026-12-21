---
description: Implement an A3 feature end-to-end — scopes fast, delegates to the minimum set of specialists, runs /code-review and /a3-plugin:review and applies every finding, then opens a PR and fixes CI until every check passes
argument-hint: <task-description> [--review-level low|medium|high|xhigh|max] [--lint|--no-lint]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent, Skill
---

# /orchestrate

Implements complete A3 features and delivers them as a pull request with every CI check
green. Optimised for **speed and low context** — the fewest agents and the fewest file reads
that still produce correct code — but the review gates, the PR, and the CI loop are **never
skipped**.

## Step 0: Access Gate (once, here only)

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
If this fails, STOP:
> "Access denied. This plugin requires authenticated GitHub access to trusted-american/a3. Run `gh auth login` and ensure you have repo access."

Spawned agents do NOT repeat this check — it is done here for the whole run.

Then record the starting state:
```bash
git status --porcelain     # anything already listed is NOT this run's work — never stage it
git branch --show-current
git symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##'   # base branch (A3: master)
```

## Step 1: Scope (one message, max 3 questions)

Ask only what a wrong guess would actually change. Everything else gets a stated assumption.
Batch all questions into a single message; never interrogate in rounds.

Typical must-asks (pick at most 3):
- New Firestore collection + fields, or reuse of an existing one?
- Who can access it (admin / all authenticated / owner-only)?
- Where it lives in the navigation.

Skip this step entirely when the task is single-layer or the description already answers it.

## Step 2: Targeted investigation (budget: 3 files)

Find the closest existing analogue and follow it. Use `grep -n` to locate, then a ranged
`sed -n 'A,Bp'` read of the relevant section — never a whole-file read, never a broad glob
dump. If two examples agree, stop looking. Delegate to `example-finder` only if two greps
fail to settle the convention.

Write findings into a **short brief** (paths + the pattern to copy). This brief is what
agents receive — not file contents.

## Step 3: Delegate to the minimum agent set

Spawn only the agents whose layer the task actually touches:

| Agent | Spawn when |
|-------|-----------|
| `model-writer` | New/changed Firestore model, adapter, serializer |
| `function-writer` | New/changed Cloud Function |
| `ability-writer` | Permission or `firestore.rules` change |
| `route-writer` | New route / route template / query-param controller |
| `component-writer` | New/changed Glimmer GTS component |
| `design-system-writer` | UI that needs design system component selection |
| `integration-specialist` | Change spans 3+ layers |
| `test-writer` | Tests explicitly in scope |

Order: models → (functions ∥ abilities) → (routes ∥ components ∥ design system) →
integration → tests. Parallel agents go out in **one** message.

A two-file change needs one or two agents. Nine agents is not a quality signal.

## Step 4: Mandatory review gates (both, every run, no asking)

Every run goes through **both** reviews below, in this order, on the whole change — one-file
changes included. Apply what they find **without asking the user**.

**4a. Make new files visible.** Both reviews read `git diff`, which skips untracked files:
```bash
git add -N <each new file this run created>   # intent-to-add: nothing is staged
```

**4b. Pick the `/code-review` level** from the change as it stands now — `git diff --shortstat`,
files touched, and layers touched (a layer is a Step 3 agent row). The highest matching row
wins:

| Level | When |
|-------|------|
| `low` | One layer, ≤ 3 files, ≤ 150 changed lines, no sensitive path |
| `medium` | ≤ 2 layers, ≤ 10 files, ≤ 500 changed lines, no sensitive path |
| `high` | 3+ layers, **or** > 10 files / > 500 lines, **or** any sensitive path |
| `xhigh` | A sensitive path **and** (3+ layers **or** > 25 files / > 1,000 lines) |
| `max` | Only when the user passed `--review-level max` — never chosen on your own |

Sensitive paths: `firestore.rules`, `storage.rules`, `database.rules.json`, `app/abilities/`,
`app/models/permission.ts`, `app/authenticators/`, `app/services/session.ts`,
`app/services/current-user.ts`, `functions/src/auth/`, anything Stripe
(`functions/src/https/stripe/`, `functions/src/utils/stripe*`, `app/**/stripe*`), any webhook
handler, and `.github/workflows/`.

`--review-level <level>` overrides the table. `ultra` is never used — the user launches and
pays for it, not an agent. State the chosen level and the reason in one line.

**4c. Run `/code-review`:** invoke the built-in `code-review` skill (not the
`code-review:code-review` plugin skill, if one is installed) with args `<level> --fix`. It reviews
the working-tree diff and applies its findings to the working tree.

**4d. Run `/a3-plugin:review`:** invoke the `a3-plugin:review` skill with args `--fix` (plus
`--lint`/`--no-lint` if the user passed one). It runs after 4c so it also reviews the
code-review fixes, and with `--fix` it applies every BLOCK, CHANGES and LINT finding without
asking.

**Applying findings.** Implement every finding from both reviews. Never ask the user to
confirm. The only findings that may stay unapplied:
- **Contradictions** between the two reviews — `/code-review` wins on correctness and security
  bugs, `/a3-plugin:review` wins on A3 conventions.
- **Patterns A3 does not use.** The codebase outranks the reviewer: if one `grep` shows A3
  doesn't use the pattern a finding prescribes (or recent files do it differently), it is a
  false positive.

Each one left unapplied goes in the PR body under **Review findings not applied**, with its
evidence (the grep, or the finding it contradicts). Never drop one silently.

Each review runs **once**. Do not loop the reviews — CI is the next gate.

## Step 5: Open the PR (always)

Every run ends in a pull request. Do not offer — do it.

1. **Branch.** On the base branch → `git switch -c <type>/<short-slug>` (the working tree comes
   along). Already on another branch → keep it.
2. **Commit only this run's files** — every path this run created or modified; never
   `git add -A` or `git add .`, and never anything that was already dirty in Step 0:
   ```bash
   git add <this run's paths>
   git commit -m "<type>(<scope>): <summary>"   # conventional commits, as A3's history uses
   ```
   Never `--no-verify`. If a hook fails, fix the cause and commit again.
3. **Push and open the PR as ready for review — never a draft.** Every A3 CI job carries
   `if: github.event.pull_request.draft == false`, so a draft PR runs **no checks at all**.
   ```bash
   git push -u origin HEAD
   gh pr create --base <base> --title "<type>(<scope>): <summary>" --body-file <file>
   ```
   If the branch already has a PR, reuse it; if that PR is a draft, run `gh pr ready <number>`.
   PR body: summary, file manifest, manual steps, the `/code-review` level used, and
   **Review findings not applied** (when there are any).

## Step 6: Drive CI to green (always)

Loop until **every** check on the PR passes.

All of it happens on GitHub: the PR lives on `trusted-american/a3`, and the checks are A3's
GitHub Actions `ci.yml` jobs — Lint, Test (unit + integration), the four acceptance
partitions (tma, admin, agent, other), and Test (Functions). CD is `deploy.yml`, which runs
only when a GitHub release is published and deploys straight to production; it is not part
of this loop. Never publish a release or trigger a deploy.

1. **Wait for the checks.** They can take a minute to register after a push — if `gh pr checks`
   reports none yet, wait and retry. Then run `gh pr checks <number> --watch --interval 30` in
   the background (a full A3 run outlasts a foreground command timeout) and continue when it
   exits.
2. **All green** → Step 7.
3. **A check failed** → read the failure; don't guess:
   ```bash
   gh run list --branch <branch> --limit 5
   gh run view <run-id> --log-failed | tail -n 200
   ```
   Fix the root cause in code, commit (this run's paths only), push, and go back to 1.
4. **Possible flake** — a failure in code this PR does not touch: rerun it once with
   `gh run rerun <run-id> --failed`. If it fails again it is real; fix it.
5. **Already failing on the base branch** — fix it anyway; the goal is every check green. Give
   it its own commit and call it out in the PR body.
6. **Merge conflicts** block CI: `git fetch origin && git merge origin/<base>`, resolve, push.
   Never rebase or force-push a pushed branch.

Never make CI green by weakening it: no deleted or skipped tests (`skip`, `only`, `todo`), no
`eslint-disable`, `@ts-expect-error`, `@glint-expect-error` or `any` to silence an error, no
lowered thresholds, no `.github/workflows/` edits to dodge a job. Fix the code.

Stop early **only** for a blocker no code change can clear — missing secrets or permissions, a
CI or GitHub outage, a required human approval — and report it exactly. Never merge the PR.

Do not run tests, builds, type-checks, or emulators locally (`ember test`, `ember-tsc` (beyond the opt-in lint),
`pnpm build`, `firebase emulators:*`, `tsc`) — CI runs them; read its logs. Lint stays
opt-in: `--lint`/`--no-lint` → `lint:` in `.claude/a3-plugin.local.md` at the A3 repo root →
default **off**.

## Step 7: Deliver

1. PR link and final check status — every check green, or the exact blocker.
2. File manifest — every path created/modified, one line each.
3. Manual steps (Firestore indexes, env vars, router entry, translation keys).
4. Review summary — the `/code-review` level and why, findings applied from each review, and
   any not applied with the reason.
5. CI rounds — how many pushes it took and what each one fixed.

## Critical Rules

- Fewest agents, fewest reads. Fan-out costs the user real time.
- Never read a whole file to learn a convention.
- Prefer GTS route templates; controllers only for query params or page-level state.
- Frontend abilities and `firestore.rules` must always change together.
- Both reviews run on every task, and their findings are applied without asking.
- Every run ends in a non-draft PR with every CI check green — or an exact blocker.
- CI is the verifier — never run tests or builds locally.
- Never merge, never force-push, never weaken a check to make it pass.
