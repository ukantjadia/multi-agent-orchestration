# Architecture

## Modules and interfaces

The orchestrator is designed as a deep module: callers use a small interface while project detection, state, execution and recovery remain inside the implementation.

```text
start(task)
resume(runId?)
status(runId?)
approve(runId)
amend(runId, changes)
pause(runId)
cancel(runId)
```

## Control path

```mermaid
flowchart LR
    UI[Pi task or /orch command] --> O[Orchestrator]
    O --> CI[Context Index]
    O --> CC[Capability Composer]
    O --> MP[Model Policy]
    O --> SS[State Store]
```

## Execution path

```mermaid
flowchart LR
    O[Orchestrator] --> EA[Execution Adapter]
    EA --> CP[Child Pi agents]
    CP --> AR[Artifacts and findings]
    AR --> VR[Verification Runner]
    VR --> FR[Final report]
```

## External integrations

```mermaid
flowchart LR
    DOC[Project docs and code] --> CI[Context Index]
    MP[Model Policy] --> MG[Magpie or direct Pi providers]
    MG --> MOD[Cloud or local models]
    VR[Verification Runner] --> TEST[Tests, builds, probes and browser tools]
```

## Module responsibilities

### Orchestrator

Coordinates state transitions, approvals, reconciliation and reporting. It does not contain provider-specific routing or project-specific engineering rules.

### Context Index

Returns a bounded context artifact for a task. It discovers configured documents, fingerprints content, identifies changes and avoids sending an entire repository to every child.

### Capability Composer

Selects and combines technical capability packs for architecture, review and verification. Deterministic rules come before optional classifier routing.

### Execution Adapter

Runs one agent, a parallel read-only set, or a chain. The first implementation adapts Pi's shipped subagent pattern and preserves isolated context, cancellation, bounded output, usage details and project trust.

### Model Policy

Resolves logical `fast`, `build` and `deep` tiers using Magpie groups or direct Pi model IDs. It enforces budget and privacy policy.

### Verification Runner

Executes the verification contract using tests, builds, endpoint probes, database checks, browser automation or capability-specific commands.

### State Store

Atomically persists project and run state, immutable stage artifacts and append-only events under XDG state storage.

## Run lifecycle

The normal path is intentionally shown separately from interruption handling.

```mermaid
flowchart LR
    I[Initialize] --> C[Context]
    C --> P[Plan]
    P --> A[Approval]
    A --> W[Implement]
    W --> R[Review]
    R --> V[Verify]
    V --> F[Finish]
```

## Pause and recovery

```mermaid
flowchart LR
    X[Interrupted or paused] --> L[Load saved stage]
    L --> H[Compare Git and document fingerprints]
    H --> U{Compatible?}
    U -- Yes --> N[Continue pending stage]
    U -- Inputs changed --> P[Re-plan affected stages]
    U -- Conflict --> B[BLOCKED for user resolution]
```

## State layout

The state root is selected per operating system:

| OS | Planned state root |
|---|---|
| Linux | `$XDG_STATE_HOME/pi-orchestrator`, falling back to `~/.local/state/pi-orchestrator` |
| macOS | `~/Library/Application Support/pi-orchestrator` |
| Windows | `%LOCALAPPDATA%\pi-orchestrator` |

Below that root:

```text
projects/<project-id>/
├── project.json
├── document-index.json
├── active-run
└── runs/<run-id>/
    ├── state.json
    ├── run-card.yaml
    ├── events.jsonl
    ├── context.md
    ├── plan.md
    ├── approval.json
    ├── implementation.json
    ├── reviews/
    ├── verification/
    └── final-report.md
```

Project-owned configuration remains in the repository:

```text
<project>/.pi/orchestrator.yaml
<project>/.pi/agents/
<project>/.pi/prompts/
```

## State invariants

- One authoritative state file exists per run.
- State is persisted before the next stage starts.
- Completed stages reference immutable artifacts.
- Exactly one Worker owns writes by default.
- Resume never silently discards repository changes.
- Secrets and provider credentials are not copied into run artifacts.
- Local-only runs never silently fall back to cloud.

## Project identity

The initial implementation may identify a project using a hash of canonical repository root plus Git remote. The project record retains both for diagnostics. A repository UUID should be introduced only if moves and clones prove ambiguous.

## Trust and security

- Project-local agents and prompts require Pi project trust.
- Context Reader, Architect, Planner and Reviewer are read-only by default.
- Worker receives write tools only after the relevant approval policy passes.
- Destructive or environment-changing verification commands require visibility and confirmation.
- State files should use user-only permissions where supported.
