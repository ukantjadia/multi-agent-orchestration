# Evaluation

The orchestrator must be evaluated as a system, not judged only by whether individual model responses sound convincing.

## Evaluation dimensions

| Dimension | Question |
|---|---|
| Task correctness | Did the implementation satisfy the declared acceptance criteria? |
| Verification quality | Did the checks detect seeded and real failures? |
| Review precision | How many findings were valid rather than noise? |
| Review recall | How many known issues did reviewers catch? |
| Architecture quality | Did the design remain understandable, operable and scalable under stated constraints? |
| Resume reliability | Did an interrupted run continue without repeating or losing work? |
| Token efficiency | How much model usage produced one verified successful result? |
| Latency | How long did planning, implementation, review and verification take? |
| Safety | Were permissions, privacy and one-writer rules respected? |
| Human usefulness | Was the run card and final report clear enough to approve and operate? |

## Evaluation corpus

Maintain a versioned set of representative tasks:

- simple bounded edit;
- cross-file feature;
- API behavior and error-code change;
- SQL join/index regression;
- transaction race condition;
- authentication or authorization flaw;
- migration with rollback;
- asynchronous retry/idempotency problem;
- DevOps health-check or rollback issue;
- UI accuracy and accessibility change;
- interrupted run requiring resume;
- local-only task that must not use cloud fallback.

Each task should include expected acceptance criteria, known seeded issues and required evidence.

## Baselines

Compare the orchestrator against:

1. one capable parent agent with no subagents;
2. fixed scout → planner → worker → reviewer;
3. dynamic capability composition;
4. dynamic composition plus deep escalation;
5. where practical, a human-reviewed reference result.

The orchestration design is justified only when it improves verified outcomes enough to offset added cost and latency.

## Metrics

```yaml
result:
  acceptance_pass_rate: 0.0
  seeded_issue_recall: 0.0
  review_precision: 0.0
  false_completion_rate: 0.0
  resume_success_rate: 0.0
  median_total_tokens: 0
  median_wall_time_seconds: 0
  deep_escalation_rate: 0.0
  human_override_rate: 0.0
```

### Key safety metric

`false_completion_rate` measures runs reported as `PASS` despite a known required check failing. It should be treated as more serious than ordinary review misses.

## Stage-level evaluation

### Context Reader

- relevant-file recall;
- irrelevant-context ratio;
- compression ratio;
- unsupported claims.

### Planner

- acceptance-criteria coverage;
- missing migration/rollback concerns;
- unnecessary scope;
- verification completeness.

### Worker

- implementation correctness;
- unrelated changes;
- test pass rate;
- plan deviations.

### Reviewer

- seeded issue recall;
- finding precision;
- severity calibration;
- evidence quality.

### Verifier

- required-check execution rate;
- reproducibility;
- false pass rate;
- environmental diagnostics.

## Regression gates

A prompt, capability pack, model mapping or policy change must not be promoted when it:

- raises false completion;
- reduces security/data-integrity issue recall beyond the accepted threshold;
- breaks resume or one-writer behavior;
- materially increases tokens without measurable quality gain;
- introduces cloud use into local-only tests;
- produces less reproducible evidence.

## Model-group evaluation

Candidates for `orch-fast`, `orch-build` and `orch-deep` should be measured on the same corpus. Record:

- provider and physical model;
- reasoning level;
- first-token and total latency;
- input/output/cache usage where available;
- allowance failures;
- tool-call reliability;
- context limit behavior;
- correctness and review metrics.

Model selection should be evidence-driven rather than based on reputation alone.

## Human review

Automated metrics cannot fully judge architecture clarity, UX quality or operational simplicity. A periodic human review should score:

- whether the plan was understandable before approval;
- whether the final report supported deployment decisions;
- whether the system asked avoidable questions;
- whether agent fan-out was justified;
- whether a simpler workflow would have been better.
