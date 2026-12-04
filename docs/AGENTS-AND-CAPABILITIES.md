# Agents and Capability Packs

## Why composition

A fixed agent for every technology creates overlap and unnecessary fan-out. This design keeps generic roles and composes the expertise required by the task.

```mermaid
flowchart LR
    R[Generic Reviewer] --> A[API contracts]
    R --> S[SQL and indexes]
    R --> C[Concurrency]
    R --> SEC[Security]
    R --> OPS[DevOps]
    R --> UI[UI/accessibility]
    A --> CR[Composed reviewer instance]
    S --> CR
    SEC --> CR
```

## Generic role contracts

### Context Reader

Returns relevant documents, files, symbols, observed behavior, evidence, unknowns and risks. It does not plan or edit.

### Architect

Explores interfaces and seams using selected capabilities. It identifies scalability, operational and migration consequences. It does not edit.

### Planner

Produces one bounded plan, acceptance criteria, verification contract and rollback approach. It does not edit.

### Worker

Implements the approved plan, runs required checks and reports deviations. It is the only default write-capable role.

### Reviewer

Receives selected capability packs and returns ranked, evidenced findings. It does not edit.

### Verifier

Runs the verification contract and records command-level evidence. It does not invent success from code inspection alone.

### Chairman

Synthesizes conflicting architecture results or a three-member council into one recommendation.

## Initial capability catalog

### API contracts

Routes, methods, request/response schemas, status and error codes, pagination, compatibility, idempotency and information leakage.

### SQL and indexing

Joins, indexes, query plans, N+1 behavior, constraints, transactions, isolation levels, migrations and rollback.

### Concurrency and writes

Race conditions, lost updates, write contention, locking, optimistic concurrency, duplicate work and idempotency.

### Authentication and authorization

Identity, sessions, token validation, roles, permissions, tenant isolation, recovery and revocation.

### Security

Threat modeling, injection, secrets, sensitive logs, rate limiting, unsafe redirects, encryption and audit trails.

### Performance and scalability

Latency, throughput, memory, connection pools, caching, hot paths, horizontal scaling and first realistic bottleneck.

### DevOps and deployment

Builds, environments, configuration, secrets, health checks, deployment, rollback, infrastructure drift and release safety.

### Observability

Structured logs, metrics, traces, correlation IDs, dashboards, alerts and operational diagnosis.

### Data pipelines

Batch/streaming choices, ordering, replay, retries, checkpointing, backpressure, dead letters, schema evolution and data quality.

### UI accuracy

Visual hierarchy, spacing, typography, responsive behavior, loading/empty/error states and approved references.

### Accessibility

Keyboard navigation, focus, labels, semantic structure, contrast, assistive technology and recoverable errors.

### Frontend engineering

State ownership, rendering, request lifecycle, caching, component interfaces, bundle impact and browser behavior.

### Testing and release

Test selection, fixtures, boundary cases, integration evidence, release checks and rollback verification.

## Three-member council

Council perspectives are task-specific rather than fixed globally.

### UI example

- user and interaction advocate;
- visual and accessibility reviewer;
- frontend feasibility and performance reviewer.

### Backend example

- scalability and reliability;
- simplicity and maintainability;
- security and operations.

### Data example

- correctness and integrity;
- throughput and operability;
- simplicity and cost.

The Chairman receives independent outputs and produces one decision.

## Future extension point

Capability packs should be Markdown assets with a small schema, so users can add or edit expertise without changing TypeScript. The implementation should validate names and references, then compose only selected packs into the child system prompt.
