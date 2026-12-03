---
description: "Audit automated test coverage: inventory, measured code coverage, quality, critical-product coverage, sustainability, and CI cost"
---

Audit how effectively the automated test suite supports sustainable, rapid development as the codebase grows. Produces an evidence-based report with an executive summary for non-technical stakeholders, measured quantitative results, strengths, critical gaps with risks, and prioritised recommendations.

**Project settings:** Read `.claude/project.md` for project-specific configuration (GitHub repo, file paths, docs repo, test commands) before executing. Use those values throughout.

> **Stack note:** The coverage, pgTAP, and CI-cost steps assume a **Vitest or Jest** suite with **GitHub Actions** CI, and (for the row-level-security cross-reference) **Supabase**. If the project differs, adapt those steps: detect the actual test runner, CI provider, and DB, and keep the rest provider-agnostic.

**IMPORTANT: This workflow requires EXECUTION, not description. When a step says "do X", actually do it.**

**CRITICAL - this is an audit only.** Do NOT modify application code, tests, or CI configuration. The one permitted mutation is a *temporary* install of a coverage provider when the project has none; it MUST be restored at the end so `package.json`, the lockfile, and `node_modules` are left exactly as found. Verify a clean tree before finishing.

**Measure, don't estimate.** Run the real coverage tool and parse its output. Never infer coverage from the number of test files. Label every figure in the report by provenance: **MEASURED** (ran a tool / counted real data), **QUALITATIVE** (a judgement from reading code), **ESTIMATE** (calculated from measured inputs where the true value is not directly readable), **UNVERIFIABLE** (could not confirm with available access). Do not invent industry benchmarks or unsupported claims.

**Output location:** Check project.md for the "Audit Output" section. Write the report to the same directory as other audit files, named `<prefix>_Test_Coverage_Audit.md` (match the prefix of sibling audit files; e.g. `ACME_`). If no audit directory is configured, write to the plans directory. If an output file already exists, preserve any `## Changelog` section.

---

## Workflow

### 1. Prepare scratch space

```bash
SCRATCH="/tmp/test-coverage-audit-$(date +%s)"
mkdir -p "$SCRATCH/coverage"
echo "$SCRATCH"
```

### 2. Scout phase (foreground)

Map the test infrastructure yourself (fast, cheap) so the measurement and agent steps are correctly scoped. Determine and record to `$SCRATCH/scout.md`:

- **Test runner & config:** vitest/jest; read the config (environment, pool, include globs, setup files, any sharding/sequencer, existing coverage config).
- **Coverage tooling present?** Check for `@vitest/coverage-v8`/`-istanbul` or jest `coverage` in deps AND in `node_modules`. Record whether coverage is currently measured or enforced anywhere (config thresholds, CI step). *If absent, this is itself a finding.*
- **CI:** read `.github/workflows/*`. Note jobs, the required merge-gate job, test sharding, path filters/affected-test selection, caching, and any DB test job.
- **Branch protection:** `gh api repos/{owner}/{repo}/rulesets` (or `.../branches/{b}/protection`) - which checks are required, strict mode, required approvals.
- **Local hooks:** read `.husky/*` (pre-commit, pre-push) - are tests enforced locally?
- **Inventory counts (MEASURED):** test files; `.ts` vs `.tsx`; test dirs; pgTAP/DB test files and summed `plan(N)`; presence of any E2E (Playwright/Cypress/Puppeteer); `.skip`/`.only`/`.todo` counts; total source files and LOC excluding tests (the coverage denominator).

Record the exact test commands from package.json (`test`, `test:run`, etc.) and the sharding scheme.

### 3. Measure coverage and pass/fail (foreground - the signature evidence step)

Keep this in the foreground; it installs/restores tooling and must not race other work.

**a. Back up manifests** so the temporary install can be reverted:

```bash
cp package.json "$SCRATCH/package.json.bak"
cp package-lock.json "$SCRATCH/package-lock.json.bak" 2>/dev/null || true
git status --short > "$SCRATCH/git-before.txt"
```

**b. If no coverage provider is installed, add one temporarily, matched to the runner version** (mismatched versions error out). For vitest:

```bash
VV=$(node -e 'console.log(require("./node_modules/vitest/package.json").version)')
npm install --no-save "@vitest/coverage-v8@$VV"
```

(For jest, coverage is built in - skip the install.)

**c. Run the full suite with coverage to JSON reporters.** Do NOT edit the committed config. Prefer CLI flags; if the project's aliases/setup make flags insufficient, write a throwaway config in the repo root that imports the committed config and adds only a `coverage` block (`provider`, `all: true`, `include: src/**`, sensible excludes, `reporter: ['json','json-summary','text-summary']`, `reportsDirectory` under `$SCRATCH`, `reportOnFailure: true`), run with `--config`, then delete it. `all: true` is essential - it counts untested files as 0% for an honest denominator. Run in the background with a generous timeout (large suites take many minutes) and wait for completion.

**d. Separately capture authoritative pass/fail/skip** with the JSON reporter (no coverage), writing results to `$SCRATCH/results.json`. A local full run may exit non-zero for environment reasons (missing env, generated files, or uncommitted work-in-progress) even when CI is green; parse `numTotalTests`/`numPassedTests`/`numFailedTests`/`numPendingTests` and list the failing files, then **characterise why** (check `git status` for uncommitted WIP touching the failing files). Report CI as the authoritative green gate; explain local failures rather than reporting them as suite defects.

**e. Parse the coverage JSON** (`coverage-summary.json`) with a small node script to produce:
- Totals: statements / branches / functions / lines (pct + covered/total).
- **By product area:** aggregate per top-level source dir and meaningful sub-areas.
- **Frontend vs backend:** e.g. `.tsx` vs `.ts` (note the heuristic).
- **0%-coverage files:** count, % of files, bucketed by directory, and the largest untested files by statement count.
- Record which paths were excluded from the measurement.

**f. RESTORE immediately:**

```bash
# remove the temporary provider and any throwaway config
rm -rf node_modules/@vitest/coverage-v8
rm -f ./vitest.coverage.audit.config.* 2>/dev/null || true
# confirm manifests untouched vs committed state
git diff --quiet package.json package-lock.json && echo "manifests CLEAN" || echo "MANIFESTS CHANGED - restore from $SCRATCH/*.bak"
git status --short
```

If anything diverged from `git-before.txt`, restore from the `.bak` copies. The tree must show only pre-existing changes, none introduced by this audit.

### 4. Deep-analysis agents (parallel, background)

Launch the following agents in a **single message** with `run_in_background: true`. Give each the scout summary and the measured coverage numbers as context. Each returns a structured markdown report as its final message (its reply IS the deliverable - tell it so). Instruct every agent: read-only, do not modify anything; cite `file:line` evidence; quantify with greps where possible; distinguish MEASURED from QUALITATIVE; do not invent benchmarks.

**a. `test-quality`** - Assess suite quality by reading 25-35 representative test files across every area plus shared helpers/fixtures:
- Behaviour vs implementation detail (observable outcomes vs brittle spy-count/internal-state assertions) - good and bad examples.
- Mock reliability: how external services (esp. the DB) are mocked; is there a shared, constraint-enforcing mock builder or per-suite hand-rolled doubles that can drift and give false confidence? Are auth/permission outcomes stubbed such that a real authz bug would pass?
- Redundant tests and weak assertions - quantify (`grep -rhoE "toBeDefined|toBeTruthy|not\\.toThrow|toBeFalsy"`), flag any false-confidence pattern (e.g. `queryBy...().toBeDefined()` which always passes), and any file-text `.toContain` "tests" that assert source/SQL strings rather than behaviour.
- Failure-scenario and edge-case coverage vs happy-path-only.
- Maintainability: oversized files, duplication, helper reuse.
- End with the 3-5 most important quality concerns.

**b. `critical-coverage`** - Map coverage of the critical product areas; for each give what is WELL covered (evidence), the GAP (evidence), and the RISK:
- Authentication & authorization: middleware/route protection and action/API-level authz; which guards are tested vs stubbed.
- Data privacy & access controls: cross-reference DB tables with row-level security against the DB-security (pgTAP) tests - compute "X of Y RLS-enabled tables have a dedicated test"; call out sensitive untested tables (financial/PII/special-category) and storage-bucket policies.
- Core business logic: the highest-stakes domain rules - are they covered, and at which layer(s)?
- Critical user journeys: since there is likely no E2E, assess how much of each end-to-end journey is covered by integration-style tests vs untested, and whether any test proves the steps work *together*.
- External service integrations: for each (payments, video, email, storage, captcha, error/analytics), is it mocked, and is error/wiring behaviour tested?
- End with the top 5 critical-coverage gaps ranked by risk.

**c. `ci-cost`** - Gather ACTUAL CI efficiency and operating-cost data via `gh` (flag anything unverifiable):
- Repo privacy and plan (`gh repo view`, `gh api /orgs/{org}`); runner type and billing multiplier.
- Average wall-clock per run over a recent window (`gh run list --json ...`), broken down by event/branch; runs per PR.
- Billed minutes: sum per-job durations (rounded up per job) for each run type from `gh run view <id> --json jobs`; project monthly from run counts. Try billing APIs; if they return empty/410, label minute/cost figures ESTIMATE and say so.
- Parallelisation effectiveness (shard balance across sample runs) and caching (install-step durations: cache hits vs full installs).
- How consumption scales as the suite grows (sharding keeps wall-clock flat but billed minutes grow linearly; does the affected-test fast path actually fire, or do most runs hit the full suite?).
- Opportunities to maintain/improve efficiency, ordered by estimated saving.

(Sustainability - execution time, CI enforcement, reliability - is assembled from the scout data plus the `ci-cost` agent; you can also spin a dedicated agent if the suite is large.)

### 5. Wait and verify

Wait for all agents. Confirm each returned a substantive report (not a "waiting for another agent" stub); if an agent returned a stub, resume it (SendMessage) asking for its complete compiled findings. Re-launch any that failed.

### 6. Assemble the report

Combine the measured results and agent findings into one markdown document at the output path. Lead with a provenance key (MEASURED / QUALITATIVE / ESTIMATE / UNVERIFIABLE). Section order:

1. **Executive summary** - for non-technical stakeholders: plain-language state of the suite, the headline coverage number, and the 2-3 findings that most affect risk. No jargon.
2. **Test inventory** (MEASURED) - totals; pass/fail/skip (with the local-vs-CI explanation); breakdown by type (unit / component / integration-style / DB-security / E2E); note if E2E is absent.
3. **Code coverage** (MEASURED) - headline table; by product area; frontend vs backend; files excluded; the 0%-coverage set bucketed. State the tool, flags, and any caveat from failing tests during the run.
4. **Test quality** (QUALITATIVE + measured support) - from `test-quality`.
5. **Critical product coverage** - from `critical-coverage`, organised by the five areas with evidence and risk.
6. **Development sustainability** - execution time, CI enforcement & merge gate, local-hook enforcement, reliability (skip/only/flake controls), and a verdict on whether the strategy supports continued rapid development.
7. **CI efficiency & operating cost** - from `ci-cost`, with sample sizes and provenance labels on every figure.
8. **Strengths.**
9. **Critical gaps & risks** - a ranked table (gap | evidence | risk).
10. **Prioritised recommendations** - grouped P1..P5; frame as proposed actions for the team, not changes made. Note any invariant that is advisory-only vs enforced.
11. **Appendix - methodology & caveats** - tools, commands, sample sizes, and every known caveat (e.g. billing unverifiable, frontend/backend heuristic, WIP failures during the run, no benchmarks cited).

Formatting: use tables for quantitative results; include `file:line` for findings; never include secrets, tokens, or PII; follow the project's copy conventions (e.g. avoid em dashes if the project forbids them; use the project's plain naming).

### 7. Clean up

```bash
rm -rf "$SCRATCH"
```

Then re-verify the working tree is clean of audit artifacts (no leftover coverage config, no `@vitest/coverage-v8` in `node_modules` that was not there before, manifests unchanged).

### 8. Commit and push

- Determine which repo the output file belongs to (main repo or docs repo per project.md).
- Stage only the audit file. Commit: `"Update test coverage audit: <brief summary of key findings>"`.
- Ask the user before pushing (do not push automatically).
