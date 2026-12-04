# Controlled Automated Evolution

Automated evolution means improving prompts, capability packs, routing and policies from measured run outcomes. It does **not** mean allowing an agent to silently rewrite the live orchestrator.

## Principles

- Measurement precedes optimization.
- Candidates are evaluated outside the live path.
- Every promoted change is versioned and reversible.
- Security, privacy and false-completion regressions block promotion.
- Human approval is the default for policy and permission changes.
- Project-specific learning must not silently become a global rule.

## Evolution loop

```mermaid
flowchart LR
    O[Observe completed runs] --> D[Detect repeated failure or waste]
    D --> P[Propose candidate change]
    P --> S[Run in sandbox]
    S --> B[Benchmark against current version]
    B --> G{Pass promotion gates?}
    G -- No --> X[Reject and record reason]
    G -- Yes --> H{Human approval required?}
    H -- Yes --> A[Approve]
    H -- No --> V[Version candidate]
    A --> V
    V --> C[Canary use]
    C --> M[Monitor]
    M --> R{Regression?}
    R -- Yes --> RB[Rollback]
    R -- No --> PR[Promote]
```

## What may evolve

- capability-pack wording and checklists;
- Context Reader compression rules;
- task-to-capability selection rules;
- reviewer severity calibration;
- verification-contract suggestions;
- model-group membership;
- budget thresholds;
- reusable workflow templates.

## What must not evolve automatically

- write permissions;
- secret access;
- destructive-command approval;
- cloud/local privacy policy;
- project trust;
- provider credentials;
- production deployment permission;
- the definition of required verification;
- removal of safety checks.

These require explicit human approval.

## Sources of evolution signals

- repeated reviewer findings missed during planning;
- failed or flaky verification checks;
- human amendments to run cards;
- rejected assumptions;
- repeated deep-model escalation;
- excessive irrelevant context;
- high token use without quality improvement;
- false `PASS` results;
- frequently accepted or rejected review findings;
- project-specific recurring patterns.

## Candidate format

```yaml
candidate_id: evolution-001
source:
  runs:
    - run-101
    - run-119
problem: SQL reviewers repeatedly miss partial-index applicability
change:
  target: capability/sql-and-indexing
  base_version: 3
  candidate_version: 4
  summary: Add predicate and representative-data checks for partial indexes
risk: medium
evaluation_suite:
  - sql-index-01
  - sql-index-04
  - api-import-03
promotion:
  human_approval: true
  canary_runs: 5
rollback_to: 3
```

## Versioning

Every prompt, capability pack, routing policy and verification schema should have a stable identifier and version. Run artifacts record the versions used, making evaluation and rollback reproducible.

## Promotion levels

### Off

No automated proposals. Manual edits only.

### Recommend — initial default

The system identifies patterns and writes candidate proposals. A human chooses whether to evaluate and promote them.

### Supervised

Low-risk wording or routing candidates are automatically benchmarked, but promotion still requires approval.

### Guarded auto-promotion — future

Only changes proven low risk across a sufficient evaluation corpus may canary automatically. Safety, permissions, privacy and required verification remain human-controlled.

## Project versus global evolution

A pattern learned in one repository remains project-local unless it passes a broader cross-project evaluation. This prevents one project's stack, conventions or failures from contaminating the generic orchestrator.

## Data handling

Evolution telemetry should store structured outcomes and artifact references, not provider credentials or unnecessary prompt contents. Users must be able to inspect and delete retained evaluation data.
