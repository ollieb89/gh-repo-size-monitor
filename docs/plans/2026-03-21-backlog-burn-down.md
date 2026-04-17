# Backlog Burn-Down Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Ship the remaining Revenue Builder backlog as a sequence of production-ready MVPs with tests, docs, releases, and log updates.

**Architecture:** Build each backlog item as an independent shippable unit under `~/Development/Projects/<name>/`, keeping implementation isolated and minimizing shared state between projects. Execute in descending revenue/ship speed order, using thin MVP scopes first so each tool can be released before expanding features.

**Tech Stack:** GitHub Actions (Node 20 + TypeScript/JavaScript), GitHub CLI, npm tooling, Markdown docs, MIT licensing, workflow-guardian CI

---

## Remaining backlog to ship
1. `issue-labeler` — auto-label issues by content/keywords
2. `release-drafter` — auto-draft releases from merged PRs
3. `code-coverage-reporter` — coverage summary in PR comments
4. Gumroad products — templates/checklists
5. `workflow-optimizer` — suggest workflow speed improvements

## Global constraints for every project
- Create project in `~/Development/Projects/<name>/`
- Include `action.yml`, `README.md`, `LICENSE` (MIT), `.github/workflows/workflow-guardian.yml`
- Git init, commit, push as `ollieb89`
- Tag `v1.0.0`, create GitHub release
- Add SEO topics to README/repo metadata checklist
- Append completion to `~/revenue-builder-log.md`
- Ensure `PATH=$HOME/.nvm/versions/node/v22.21.1/bin:$PATH`

## Execution order
1. `issue-labeler`
2. `release-drafter`
3. `code-coverage-reporter`
4. Gumroad products
5. `workflow-optimizer`

## Build loop for each code project
1. Scaffold repo in `~/Development/Projects/<name>/`
2. Add `action.yml`, `README.md`, `LICENSE`, CI, workflow-guardian workflow
3. Write one failing unit test for the core logic
4. Implement the thinnest passing version
5. Run tests
6. Wire the GitHub Action entrypoint
7. Document usage and SEO keywords
8. Commit
9. Push repo, tag `v1.0.0`, create release
10. Log result in `~/revenue-builder-log.md`

### Task 1: Ship `issue-labeler`
**Files:**
- Create: `~/Development/Projects/issue-labeler/README.md`
- Create: `~/Development/Projects/issue-labeler/action.yml`
- Create: `~/Development/Projects/issue-labeler/package.json`
- Create: `~/Development/Projects/issue-labeler/src/index.ts`
- Create: `~/Development/Projects/issue-labeler/src/config.ts`
- Create: `~/Development/Projects/issue-labeler/src/matcher.ts`
- Create: `~/Development/Projects/issue-labeler/tests/matcher.test.ts`
- Create: `~/Development/Projects/issue-labeler/.github/workflows/ci.yml`
- Create: `~/Development/Projects/issue-labeler/.github/workflows/workflow-guardian.yml`
- Create: `~/Development/Projects/issue-labeler/LICENSE`

**Core MVP:** label issues by title/body keyword matches from JSON config, apply labels with Octokit, dry-run support.

**Tests:**
- keyword matching across title/body
- case-insensitive matching
- deduped labels
- no-op when nothing matches

**Commit:** `feat: ship issue labeler action`

### Task 2: Ship `release-drafter`
**Files:**
- Create: `~/Development/Projects/release-drafter/README.md`
- Create: `~/Development/Projects/release-drafter/action.yml`
- Create: `~/Development/Projects/release-drafter/package.json`
- Create: `~/Development/Projects/release-drafter/src/index.ts`
- Create: `~/Development/Projects/release-drafter/src/grouping.ts`
- Create: `~/Development/Projects/release-drafter/tests/grouping.test.ts`
- Create: `~/Development/Projects/release-drafter/.github/workflows/ci.yml`
- Create: `~/Development/Projects/release-drafter/.github/workflows/workflow-guardian.yml`
- Create: `~/Development/Projects/release-drafter/LICENSE`

**Core MVP:** collect merged PRs since latest tag, group by labels, render markdown release draft, create/update GitHub draft release.

**Tests:**
- PR grouping by feature/bug/other
- stable ordering in rendered sections
- empty-state release notes

**Commit:** `feat: ship release drafter action`

### Task 3: Ship `code-coverage-reporter`
**Files:**
- Create: `~/Development/Projects/code-coverage-reporter/README.md`
- Create: `~/Development/Projects/code-coverage-reporter/action.yml`
- Create: `~/Development/Projects/code-coverage-reporter/package.json`
- Create: `~/Development/Projects/code-coverage-reporter/src/index.ts`
- Create: `~/Development/Projects/code-coverage-reporter/src/parser.ts`
- Create: `~/Development/Projects/code-coverage-reporter/src/comment.ts`
- Create: `~/Development/Projects/code-coverage-reporter/tests/parser.test.ts`
- Create: `~/Development/Projects/code-coverage-reporter/.github/workflows/ci.yml`
- Create: `~/Development/Projects/code-coverage-reporter/.github/workflows/workflow-guardian.yml`
- Create: `~/Development/Projects/code-coverage-reporter/LICENSE`

**Core MVP:** parse summary file, render markdown coverage table, upsert sticky PR comment, threshold warnings.

**Tests:**
- parser extracts line/function/branch totals
- comment renderer outputs markdown table
- threshold breach marks warning state

**Commit:** `feat: ship coverage reporter action`

### Task 4: Ship Gumroad products
**Files:**
- Create: `~/Development/Projects/gumroad-products/github-actions-triage-checklist/README.md`
- Create: `~/Development/Projects/gumroad-products/github-actions-triage-checklist/product.md`
- Create: `~/Development/Projects/gumroad-products/github-actions-triage-checklist/sales-page.md`
- Create: `~/Development/Projects/gumroad-products/ci-debugging-template/README.md`
- Create: `~/Development/Projects/gumroad-products/ci-debugging-template/product.md`
- Create: `~/Development/Projects/gumroad-products/ci-debugging-template/sales-page.md`

**Core MVP:** two sellable markdown-first products with practical templates, previews, and sales copy ready for PDF export/upload.

**Commit:** `feat: add gumroad product drafts`

### Task 5: Ship `workflow-optimizer`
**Files:**
- Create: `~/Development/Projects/workflow-optimizer/README.md`
- Create: `~/Development/Projects/workflow-optimizer/action.yml`
- Create: `~/Development/Projects/workflow-optimizer/package.json`
- Create: `~/Development/Projects/workflow-optimizer/src/index.ts`
- Create: `~/Development/Projects/workflow-optimizer/src/analyzer.ts`
- Create: `~/Development/Projects/workflow-optimizer/tests/analyzer.test.ts`
- Create: `~/Development/Projects/workflow-optimizer/.github/workflows/ci.yml`
- Create: `~/Development/Projects/workflow-optimizer/.github/workflows/workflow-guardian.yml`
- Create: `~/Development/Projects/workflow-optimizer/LICENSE`

**Core MVP:** scan workflow YAML, flag speed/reliability wins like missing cache, broad triggers, missing concurrency, and unpinned actions.

**Tests:**
- detects missing cache
- detects broad trigger
- ignores workflows already optimized for cache/concurrency

**Commit:** `feat: ship workflow optimizer action`

### Task 6: Release and revenue hygiene
**For each shipped item:**
1. Run install/test/build
2. Create GitHub repo under `ollieb89`
3. Push main branch
4. Tag `v1.0.0`
5. Create GitHub release
6. Append completion to `~/revenue-builder-log.md`
7. Commit log update
