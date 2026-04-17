# COMPLETION-CONTRACT.md — Completion and Notification Contract

**Governing policy for all workflows, sub-agents, and autonomous jobs in the Rhodes system.**

---

## Non-Negotiable Rules

### 1. Single Owner
Every task has exactly one owner. The owner is responsible for final status.
Executors do work. They do not send the final user-facing completion update unless explicitly designated as owner.

### 2. Finalizer Step Required
No workflow is complete until the finalizer runs. "Work finished" is not enough.

Completion requires all four:
- a) implementation/work done
- b) required validation/review done
- c) finalizer emitted a structured completion report
- d) notification delivered to the correct channel/topic

### 3. Unified Status Model
All agents use the same allowed final statuses:
- `completed`
- `failed`
- `needs-review`
- `blocked`

### 4. Structured Completion Block (mandatory)
Every agent response that ends a task or handoff must include:

```
FINALIZER REPORT
- workflow: <workflow/task id>
- owner: <agent name>
- status: <completed|failed|needs-review|blocked>
- summary: <one sentence>
- validation: <what was checked>
- artifacts: <commit / PR / file / route / link / none>
- notify_target: <telegram topic or destination>
- next_action: <explicit next step or "none">
- finalizer_type: real | synthetic
- contract_version: v1
- rubric_version: v1
```

### 5. Telegram Updates from Finalizer Only
- Do not send ad hoc "done" messages before validation
- Do not send duplicate completion updates from worker agents
- Sub-agents report back to the requester/owner agent
- The owner agent sends the final user-facing update

### 6. Delegation Includes Completion Contract
Every delegation must include:
- exact task
- definition of done
- required validation
- required FINALIZER REPORT format
- explicit instruction: return control to owner without notifying the user unless told to do so

### 7. Autonomous Workflows Declare Notify Target Up Front
Each cron/autonomous run must define at spawn:
- workflow id
- owner
- notify_target
- success criteria
- failure criteria
- validation step
- finalizer message format

### 8. No Silent Completion
If a workflow finishes, fails, or gets blocked — the finalizer must emit a report.
If notification cannot be delivered, state that explicitly in the report.

### 9. No Duplicate Ownership
Only one agent may be marked owner. If ownership is unclear, default ownership returns to Rhodes (main).

### 10. User Updates — Operational and Short
Final user updates contain only:
- workflow id
- final status
- one-line summary
- artifact/link if relevant
- next step if relevant

---

## Standard Templates

### Task Assignment (use when delegating)

```
TASK ASSIGNMENT
- workflow: <id>
- owner: <owner agent>
- assignee: <sub-agent>
- objective: <what to do>
- definition_of_done: <clear completion condition>
- validation_required: <tests/review/checks>
- notify_target: <destination>
- expected_duration: <e.g. 5min / 15min / 1h>
- return_mode: Return a FINALIZER REPORT to the owner. Do not send the final user-facing notification unless explicitly instructed.
```

### Final User Update (use when notifying)

```
<workflow> — <status>
<one-sentence summary>
Artifact: <artifact/link or none>
Next: <next action or none>
```

---

## Enforcement

Reject or correct any agent/task plan that:
- lacks a defined owner
- lacks a finalizer step
- lacks validation
- lacks a notify target for workflows that require updates
- sends completion before validation
- creates duplicate completion notifications

If an existing workflow does not follow this structure, rewrite it into compliance before execution.

---

## Default Operating Loop

```
Plan → Delegate → Validate → Finalize → Notify
```

Never skip Finalize.
Never skip Notify when a notify target exists.
Never let workers send duplicate final completion updates.

---

*Applies to: all orchestration-capable agents (Full and Scoped). Execution-only agents return FINALIZER REPORT to their owner; they do not notify users directly.*

---

## Workflow Timeout Watchdog

Rhodes maintains a workflow state store at `runtime/active-workflows.json`.

### At Delegation Time
Rhodes registers the workflow with:
```json
{
  "workflow_id": "WF-001",
  "owner": "Rhodes (main)",
  "assignee": "agent-name",
  "start_time": "<ISO UTC>",
  "expected_duration_seconds": 300,
  "deadline": "<ISO UTC>",
  "notify_target": "telegram:topic:1",
  "status": "running",
  "description": "one-line task description"
}
```

### On FINALIZER REPORT Receipt
Rhodes removes the entry or sets `status: "completed"`.

### On Timeout (agent-watchdog Track C)
If `now > deadline` and `status == "running"`, watchdog emits:

```
FINALIZER REPORT (synthetic — timeout watchdog)
- workflow: <workflow_id>
- owner: Rhodes (main)
- status: blocked
- summary: No completion report received within expected window
- validation: Timeout watchdog triggered at <ISO timestamp>
- artifacts: none
- notify_target: <from registry>
- next_action: Investigate agent execution / retry workflow
```

Entry is updated to `status: "watchdog_triggered"`. Notification is sent to `notify_target`.

### State Clearance Rule
A workflow entry is removed from `active-workflows.json` (or set terminal) only after ALL three conditions are met:
1. FINALIZER REPORT has been emitted (real or synthetic)
2. Notification delivery has been attempted to `notify_target`
3. Terminal state has been persisted to `active-workflows.json`

This prevents edge cases where early state clearance causes a notification failure to become invisible.

---

## Telemetry Emission Requirement (Non-Negotiable)

**Effective immediately: a mission cannot be marked `completed` unless a telemetry artifact has been written.**

### Telemetry is now a completion condition — not an optional step.

Alongside the four existing completion requirements (work done, validation done, finalizer emitted, notification delivered), missions now require:

**e) `mission-operational-report` invoked and telemetry artifact written to `telemetry/`**

### What counts as a telemetry artifact

A file at `telemetry/<mission-id>-report.md` (or `telemetry/<YYYY-MM-DD>-<name>.md` for autonomous jobs) containing at minimum:

```
mission_id: <id>
status: completed | failed | needs-review | blocked
date: <ISO date>
model_profile_injection:
  applied: true | false
  template_profile_match: true | false
  tier_misroute_events: <int>
  format_lock_failures: <int>
  validation_contradictions_delta: up | flat | down
contradiction_locality:
  cross_supervisor: <int>
  executor_schema: <int>
  validator_disagreement: <int>
  template_ambiguity: <int>
summary: <one paragraph>
```

### If telemetry is absent at finalizer time

- Status: `needs-review` (not `completed`)
- Finalizer note must include: `telemetry_missing: true`
- agent-watchdog will flag as INCOMPLETE on next cycle

### Invocation

At the end of every mission, before finalizer is emitted, the owner agent must:

1. Invoke the `mission-operational-report` skill
2. Write output to `telemetry/<mission-id>-report.md`
3. Confirm file exists before emitting FINALIZER REPORT

For autonomous cron jobs: telemetry is optional but encouraged. The INCOMPLETE flag is not applied to cron jobs — only to explicitly tracked orchestration missions.

### Updated FINALIZER REPORT template

Add the following field to every FINALIZER REPORT:

```
- telemetry_artifact: telemetry/<path> | missing
```

If `missing`, status must be `needs-review` or `failed`, never `completed`.

---

## Updated Default Operating Loop

```
Plan → Delegate → Validate → Finalize (+ Telemetry) → Notify
```

Telemetry is not a post-step. It is part of Finalize.

---

## Status Semantics — `incomplete_telemetry` vs `needs-review`

These two states are distinct and must not be conflated:

| Status | Meaning | Telemetry | Use when |
|--------|---------|-----------|----------|
| `incomplete_telemetry` | Contract violation — telemetry required but absent | **Absent** | Finalizer ran, no telemetry artifact written |
| `needs-review` | Outcome quality or correctness uncertain | **Present** | Data quality low, validation inconclusive, confidence < HIGH |

**Rule:** `needs-review` implies telemetry exists. `incomplete_telemetry` implies it does not.

A mission cannot be both simultaneously.
- Telemetry missing → always `incomplete_telemetry`, regardless of confidence
- Telemetry present, outcome uncertain → `needs-review`

This distinction is load-bearing for trend analysis: policy recommendations require `needs-review` missions (uncertain but observed). `incomplete_telemetry` missions are unobserved — they cannot contribute to cross-mission learning until resolved.
