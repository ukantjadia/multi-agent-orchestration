# Token and Allowance Budgets

## Why usage grows

Approximate usage is:

```text
parent context
+ context sent to each child
+ child outputs
+ peer/review rounds
+ retries and repeated context
```

The most common waste is repeatedly sending the same large project documents to every agent.

## Controls

1. Read and compress documents once.
2. Cache fingerprints for unchanged documents.
3. Pass artifacts rather than the full parent conversation.
4. Activate only relevant capabilities.
5. Use fast models for discovery and bounded checks.
6. Reserve deep models for high risk or unresolved conflict.
7. Keep outputs structured and concise.
8. Rerun only reviews affected by fixes.
9. Prefer deterministic commands and tests over another opinion.
10. Stop when sufficient evidence exists.

## Budget modes

### Economy

- one fast Context Reader where needed;
- parent or build-tier model plans;
- one Worker;
- at most one reviewer;
- no deep model without approval.

### Standard

- fast Context Reader;
- build-tier Planner and Worker;
- up to two relevant read-only reviewers;
- two concurrent model calls by default;
- deep model only for high risk or conflict.

### Critical

- multiple architecture perspectives;
- three-member council where useful;
- independent strong review;
- deep Chairman allowed;
- explicit approval before execution.

## Model groups

```yaml
model_groups:
  fast:
    magpie_group: group/orch-fast
    purpose: discovery, compression, bounded checklist review
  build:
    magpie_group: group/orch-build
    purpose: architecture, planning, implementation, normal review
  deep:
    magpie_group: group/orch-deep
    purpose: critical decisions, unresolved conflicts, Chairman
```

Concrete providers are deliberately not part of the orchestration interface. Initial mapping should avoid Astra and be decided after real allowance, latency, context and quality tests.

## Escalation policy

A deep call requires one of:

- architecture affects several systems;
- security or data-loss risk is high;
- ordinary planning produced conflicting designs;
- two implementation/review rounds failed;
- the user explicitly requests Critical mode.

## Reporting

The run card records estimated calls, parallel peak and deep calls. The final report records actual agents and physical models when Pi exposes them.
