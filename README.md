# Multi-Agent Orchestration

A documents-first, resumable strategy for coordinating specialized AI agents during software engineering work.

> **Project status:** design specification and starter configuration. The first runtime adapter is planned but not implemented yet.

## Why this exists

Large projects need more than one generic “coding agent.” Architecture, implementation, API behavior, SQL performance, security, DevOps, UI accuracy and verification require different kinds of attention. Running every specialist on every task, however, wastes context and model allowance.

This strategy uses:

- a small set of generic agent roles;
- task-selected capability packs;
- one Worker responsible for writes;
- parallel read-only review where useful;
- explicit verification contracts;
- durable checkpoints and resume;
- visible token/allowance budgets;
- optional Magpie model routing.

> **Core rule:** many available specialists, few activated specialists, one writer, and objective verification.

## How a run works

```mermaid
flowchart LR
    U[Task] --> L[Leader]
    L --> C[Read changed docs]
    C --> R[Run card]
    R --> A{Approve?}
    A --> P[Plan]
    P --> W[One Worker]
    W --> V[Relevant reviewers]
    V --> T[Verification]
    T --> O[PASS / CONDITIONAL / BLOCKED]
```

The detailed lifecycle, including pause, reconciliation and resume, is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Responsibilities by layer

| Layer | Responsibility |
|---|---|
| Orchestrator runtime | Workflow state, subagents, approvals, cancellation, artifacts and resume |
| Magpie (optional) | Models, providers, accounts, logical groups and fallbacks |
| Skills and capability packs | Engineering methodology and task-specific expertise |
| Project documents | Product requirements, architecture, constraints and acceptance criteria |
| Tests and commands | Final verification evidence |

## Generic roles

| Role | Responsibility |
|---|---|
| Context Reader | Produce bounded evidence from project documents and code |
| Architect | Apply selected capability packs and explore design choices |
| Planner | Create the plan, acceptance criteria and verification contract |
| Worker | Own repository writes and implementation |
| Reviewer | Inspect one or more selected technical concerns |
| Verifier | Execute the declared checks and record evidence |
| Chairman | Resolve important disagreements or synthesize a three-member council |

Capabilities include API contracts, SQL joins and indexing, transactions and race conditions, security, authentication, performance, DevOps, observability, data pipelines, UI accuracy, accessibility and testing.

## Durable workflow

```mermaid
flowchart LR
    I[Initialize] --> D[Read context]
    D --> P[Plan]
    P --> A[Await approval]
    A --> E[Implement]
    E --> R[Review]
    R --> F[Fix]
    F --> R
    R --> V[Verify]
    V --> C[Complete]

    D -.-> X[Paused / Blocked]
    P -.-> X
    A -.-> X
    E -.-> X
    R -.-> X
    V -.-> X
    X -. resume .-> D
```

Runtime state is designed to live under `~/.local/state/pi-orchestrator/`, not in the repository or chat transcript.

## Accuracy and token control

Accuracy does not come from agent count alone. The design improves confidence through independent evidence, model-family diversity where valuable, specialized review and deterministic verification.

The default `Standard` budget uses fast models for discovery, build-tier models for planning and implementation, up to two relevant reviewers, and deep models only for high-risk conflict or explicit escalation.

Read [`docs/TOKEN-BUDGETS.md`](docs/TOKEN-BUDGETS.md) and [`docs/EVALUATION.md`](docs/EVALUATION.md) for the complete policy and scorecard.

## Automated evolution

The system may learn from completed runs, but it must not silently rewrite live prompts or policies. Evolution follows a controlled loop:

```mermaid
flowchart LR
    M[Measure runs] --> P[Propose candidate]
    P --> S[Sandbox]
    S --> E[Evaluate]
    E --> A{Human approval}
    A -- Accept --> V[Version and promote]
    A -- Reject --> K[Keep current version]
    V --> R[Monitor and rollback if needed]
```

See [`docs/EVOLUTION.md`](docs/EVOLUTION.md).

## Platforms and portability

- **Linux, macOS and Windows:** Pi supports all three. The documentation and starter configuration can be used on each, but the unfinished orchestrator extension has not yet completed cross-platform validation.
- **Without Magpie:** yes. Pi can use its own configured providers directly.
- **Without Pi:** the strategy is portable, but this repository does not currently provide a working adapter for another agent runtime. Another runtime must implement the orchestrator interface, isolated agents, durable state and tool permissions.
- **With any model provider:** yes in principle, if the runtime can call it and it supports the required context/tools. Provider quality and tool behavior must be evaluated.

See [`docs/INSTALLATION.md`](docs/INSTALLATION.md), [`docs/PORTABILITY.md`](docs/PORTABILITY.md) and [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md).

## Documentation

| Document | Purpose |
|---|---|
| [`docs/README.md`](docs/README.md) | Documentation index and recommended reading order |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Settled decisions and rejected alternatives |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Modules, interfaces, state and resume |
| [`docs/WORKFLOWS.md`](docs/WORKFLOWS.md) | Planning, approval, execution, review and completion |
| [`docs/AGENTS-AND-CAPABILITIES.md`](docs/AGENTS-AND-CAPABILITIES.md) | Generic roles and composed technical expertise |
| [`docs/TOKEN-BUDGETS.md`](docs/TOKEN-BUDGETS.md) | Allowance controls and logical model groups |
| [`docs/EVALUATION.md`](docs/EVALUATION.md) | Accuracy, cost, reliability and regression evaluation |
| [`docs/EVOLUTION.md`](docs/EVOLUTION.md) | Controlled automated improvement and rollback |
| [`docs/PORTABILITY.md`](docs/PORTABILITY.md) | Providers, non-Pi runtimes and adapter requirements |
| [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md) | Current boundaries and known risks |
| [`docs/INSTALLATION.md`](docs/INSTALLATION.md) | Adoption today and planned installation path |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Implementation sequence |

## Quick start for reviewers

```bash
git clone https://github.com/ukantjadia/multi-agent-orchestration.git
cd multi-agent-orchestration
```

Start with [`docs/README.md`](docs/README.md). The configuration examples are in [`templates/`](templates/).

## Next implementation milestone

Build the smallest usable runtime adapter. Pi is the first target because it already provides extensions, project trust and isolated subagent patterns:

1. durable state and crash recovery;
2. document indexing and fingerprints;
3. run cards and approval controls;
4. generic agents plus capability composition;
5. one-writer enforcement;
6. verification contracts;
7. budget modes and usage reporting;
8. final evidence reports.

Project-specific overlays come after the generic engine works.

## License

MIT. See [`LICENSE`](LICENSE).
