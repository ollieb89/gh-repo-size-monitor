# [Revenue] CI Debugging & Security Cross-Link Campaign

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Cross-link the "CI Failure Recovery Pack" and "GitHub Actions Security Checklist" across the entire AI DevOps Actions suite and related tools to drive revenue.

**Architecture:** Systematic README updates in multiple repositories, followed by version tags (v1.1.0/v1.0.1) to signal the "shipped" update.

**Tech Stack:** GitHub CLI (gh), git, markdown.

---

### Task 1: Update workflow-guardian README

**Files:**
- Modify: `/home/ollie/Development/Projects/workflow-guardian/README.md`

**Step 1: Add CI Debugging Block**
Add the following after the existing Security Checklist block:

```markdown
---

## 🧠 Stop CI Debugging Hell

Tired of scanning logs and rerunning jobs? Grab the **[CI Failure Recovery Pack](https://trivexia.gumroad.com/l/ci-failure-recovery-pack)** — includes the **GitHub Actions Triage Checklist** and the **CI Debugging Template** to help you find and fix root causes systematically.
```

**Step 2: Commit and Tag**
Run:
```bash
cd /home/ollie/Development/Projects/workflow-guardian
git add README.md
git commit -m "docs: add CI Failure Recovery Pack cross-link"
git tag v1.1.1
git push origin main --tags
gh release create v1.1.1 --title "v1.1.1 — Revenue Cross-Link" --notes "Added link to the CI Failure Recovery Pack."
```

---

### Task 2: Update test-results-reporter README

**Files:**
- Modify: `/home/ollie/Development/Projects/test-results-reporter/README.md`

**Step 1: Add CI Debugging Block**
Add the block (as above) to the end of the file.

**Step 2: Commit and Tag**
Run:
```bash
cd /home/ollie/Development/Projects/test-results-reporter
git add README.md
git commit -m "docs: add CI Failure Recovery Pack cross-link"
git tag v1.0.1
git push origin main --tags
gh release create v1.0.1 --title "v1.0.1 — Revenue Cross-Link" --notes "Added link to the CI Failure Recovery Pack."
```

---

### Task 3: Update ai-root-cause-hints README

**Files:**
- Modify: `/home/ollie/Development/Projects/ai-root-cause-hints/README.md`

**Step 1: Add CI Debugging Block**
Add the block (as above) to the end of the file.

**Step 2: Commit and Tag**
Run:
```bash
cd /home/ollie/Development/Projects/ai-root-cause-hints
git add README.md
git commit -m "docs: add CI Failure Recovery Pack cross-link"
git tag v1.0.1
git push origin main --tags
gh release create v1.0.1 --title "v1.0.1 — Revenue Cross-Link" --notes "Added link to the CI Failure Recovery Pack."
```

---

### Task 4: Update ai-devops-actions README (The Bundle)

**Files:**
- Modify: `/home/ollie/Development/Projects/ai-devops-actions/README.md`

**Step 1: Add both Revenue Blocks**
Add the Security and Debugging blocks to the end of the file.

**Step 2: Add Agent Trace Viewer Link**
Add a "Local Companion" section or add it to the "Related tools" list.

**Step 3: Commit and Tag**
Run:
```bash
cd /home/ollie/Development/Projects/ai-devops-actions
git add README.md
git commit -m "docs: add revenue cross-links and trace-viewer reference"
git tag v1.1.0
git push origin main --tags
gh release create v1.1.0 --title "v1.1.0 — Suite Expansion" --notes "Added cross-links to security/debugging products and agent-trace-viewer CLI."
```

---

### Task 5: Update agent-trace-viewer README

**Files:**
- Modify: `/home/ollie/Development/Projects/agent-trace-viewer/README.md`

**Step 1: Add CI Debugging Block and Suite Link**
Add the block and a link to the [AI DevOps Actions Suite](https://github.com/ollieb89/ai-devops-actions).

**Step 2: Commit and Tag**
Run:
```bash
cd /home/ollie/Development/Projects/agent-trace-viewer
git add README.md
git commit -m "docs: add revenue cross-links and suite reference"
git tag v1.0.1
git push origin main --tags
gh release create v1.0.1 --title "v1.0.1 — Revenue Cross-Link" --notes "Added links to the CI Failure Recovery Pack and the AI DevOps Actions suite."
```

---

### Task 6: Final Log Entry
- Update `~/revenue-builder-log.md` with the campaign completion.
