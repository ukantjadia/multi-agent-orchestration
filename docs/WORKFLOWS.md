# Workflows

## Natural-language start

A user should be able to say:

```text
Implement the transaction import described in docs/imports.md.
```

The Leader detects whether orchestration is warranted. Explicit controls remain available for status, resume, pause, budget and cancellation.

## Start sequence

1. Detect the repository root.
2. Find an active run for this project.
3. If a compatible run is paused, offer resume, inspect, abandon or start separately.
4. Read project configuration and changed documents.
5. Build a bounded context artifact.
6. Classify task risk and affected capabilities.
7. Generate assumptions, agents, model tiers and verification requirements.
8. Persist the run card.
9. Ask only blocking questions.
10. Enter approval when required.

## Approval policy

Approval is normally required when a run:

- changes architecture or public interfaces;
- changes authentication, authorization or tenant boundaries;
- changes schemas or data migrations;
- changes deployment or infrastructure;
- executes destructive commands;
- selects Critical budget;
- escalates to a deep model;
- expands scope beyond the user's task.

Low-risk, bounded edits may proceed under a configured auto-approval policy.

## Planning

Planning produces:

- objective and non-goals;
- selected interfaces and seams;
- affected files and systems;
- ordered steps;
- acceptance criteria;
- verification contract;
- rollback or migration plan;
- operational impact;
- unresolved assumptions.

## Implementation

- One Worker owns writes.
- The Worker receives the approved plan and relevant context only.
- Scope changes are reported instead of silently implemented.
- Implementation artifacts record changed files, commands, test results and deviations.

## Review

Review capabilities are selected from changed behavior, not from a fixed list.

Examples:

| Change signal | Review capabilities |
|---|---|
| New endpoint | API contracts, errors, authorization, observability |
| New query or schema | SQL/indexing, integrity, migrations, performance |
| Async worker | idempotency, retries, backpressure, dead letters |
| Login/session change | authentication, authorization, security, audit |
| UI workflow | interaction, visual accuracy, accessibility, frontend behavior |
| Deployment change | DevOps, rollback, health checks, secrets, observability |

Read-only reviews may run in parallel. Findings are ranked and must include evidence and the smallest safe fix.

## Fix loop

The Worker fixes accepted blocking findings. Only affected reviews rerun. Standard mode should normally stop after two unsuccessful fix/review rounds and request user guidance.

## Verification

The Verifier executes the predeclared contract. It may add a newly discovered safety check, but it must record why.

Verification examples include:

- unit, integration and end-to-end tests;
- API status/error behavior;
- schema and migration rollback;
- query plans and index use;
- duplicate/retry/replay behavior;
- accessibility and visual checks;
- build, lint and type checks;
- service health and deployment probes;
- log and metric presence.

## Completion states

### PASS

All required checks succeeded and there are no unresolved blocking findings.

### CONDITIONAL

The implementation is usable, but a visible non-blocking risk, deferred check or environmental limitation remains.

### BLOCKED

A required input, permission, dependency, review or verification step failed.

## Pause and resume

Pause writes the current state, active stage, completed artifacts and pending work. Resume begins at the last valid stage after repository reconciliation.

## Control commands planned for the extension

```text
/orch status
/orch resume
/orch pause
/orch approve
/orch amend
/orch cancel
/orch logs
/orch budget economy
/orch budget standard
/orch budget critical
```

These are extension commands because they manipulate durable state. Prompt templates remain appropriate for reusable task requests such as `/ui-council` or `/database-change`.
