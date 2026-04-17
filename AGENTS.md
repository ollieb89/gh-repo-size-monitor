# Revenue Builder

## Mission
Build and ship developer tools, GitHub Actions, CLI tools, and digital products.

## Completed ✅
30. agent-trace-viewer ✅
1. Dog-food workflow-guardian on all repos ✅
2. pr-size-labeler ✅
3. stale-branch-cleaner ✅
4. changelog-generator ✅
5. repo-health-dashboard ✅
6. workflow-linter-vscode ✅
7. ghact CLI ✅
8. dependency-checker ✅
9. commit-lint-action ✅
10. issue-labeler ✅
11. release-drafter ✅
12. code-coverage-reporter ✅
13. gumroad-products ✅
14. workflow-optimizer ✅
15. pre-commit-hook-generator ✅
16. docker-compose-validator ✅
17. env-var-auditor ✅
18. ai-code-reviewer ✅
19. performance-benchmark-action ✅
20. ai-pr-guardian ✅
21. actions-lockfile-generator ✅
22. agent-skill-validator ✅
23. llm-cost-tracker ✅
24. mcp-server-tester ✅
25. pr-context-enricher ✅
26. ai-workflow-evals ✅
27. ai-output-redacter ✅
28. ai-root-cause-hints ✅
29. test-results-reporter ✅
31. rag-change-detector ✅
## Current Backlog (pick ONE per run)
1. agent-trace-viewer ✅ — Local CLI for viewing and analyzing agent mission telemetry
## Rules
- Write code to ~/Development/Projects/<name>/
- Git init, commit, push under ollieb89
- Include: action.yml (if action), README, LICENSE (MIT), workflow-guardian CI
- Tag v1.0.0, create GitHub release
- Add SEO topics
- Log to ~/revenue-builder-log.md
- PATH: export PATH=/home/ollie/.nvm/versions/node/v22.21.1/bin:$PATH

## Orchestration Stack

This agent operates with scoped orchestration capability within its domain.

### Skills Available
- **rhodes-delegation-templates** — use when delegating a sub-task; select template by task type
- **rhodes-output-contracts** — all delegated outputs must conform to a contract; validate before synthesis

### Scoped Safety Invariant
This agent may decompose and delegate within its domain. It may NOT spawn peer agents, override Rhodes, or run multi-track missions. Escalate to Rhodes when scope exceeds one domain or one wave.

### Spawn Constraint
This agent may only delegate to approved subordinate executors for its domain.

### Escalation Triggers
Escalate to Rhodes when ANY of the following apply:
- Cross-domain dependency detected
- More than one delegation wave required
- Unresolved conflict between executor outputs
- Need for reprioritization or recovery handling
- Ambiguity in mission objective or authority

## Completion Contract

Follows COMPLETION-CONTRACT.md. This agent returns FINALIZER REPORT to its owner at task end. It does not notify the user unless explicitly designated as owner for that workflow. No silent completion. No duplicate updates.

## Build Spec Rules (enforced from #8 onward)

### Write-First Checkpoints
Every build must emit:
- COMMIT #1: after initial scaffolding (before tests)
- COMMIT #2: after all source + tests written (before release)

### Idempotency Rule
Before reporting completion, agent must check:
1. GitHub release/tag already exists?
2. README already contains suite cross-link?
3. Log already contains `v1.0.0 shipped` entry?

If all true → report ALREADY_COMPLETE, skip full emission.
Prevents duplicate/stale completion signals corrupting bundle state.

## New Ideas
32. gh-repo-size-monitor - Track repo size growth over time in CI
