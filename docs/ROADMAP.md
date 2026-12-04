# Roadmap

## Phase 0 — public design

- [x] Record final decisions.
- [x] Publish architecture and workflow diagrams.
- [x] Publish token-budget policy.
- [x] Publish evaluation, limitations and portability documents.
- [x] Publish controlled automated-evolution design.
- [x] Publish starter configuration schemas.
- [ ] Gather external review and project briefs.

## Phase 1 — smallest usable extension

- [ ] Create the Pi extension package.
- [ ] Add project detection.
- [ ] Add XDG state storage with atomic writes.
- [ ] Add run state machine and append-only events.
- [ ] Adapt Pi's shipped subagent execution pattern.
- [ ] Add `/orch status|resume|pause|approve|cancel`.
- [ ] Add run-card generation and approval.
- [ ] Add one-writer enforcement.
- [ ] Add final `PASS|CONDITIONAL|BLOCKED` report.
- [ ] Add tests for state transitions and crash recovery.

## Phase 2 — documents and capabilities

- [ ] Add configurable document discovery.
- [ ] Add content fingerprints and bounded context artifacts.
- [ ] Add Markdown capability-pack schema and validation.
- [ ] Add deterministic capability selection rules.
- [ ] Add verification-contract execution.
- [ ] Add Economy, Standard and Critical budgets.

## Phase 3 — Magpie policy

- [ ] Benchmark candidates for `orch-fast`, `orch-build` and `orch-deep`.
- [ ] Record allowance, latency, context and quality results.
- [ ] Configure Magpie groups without Astra dependency.
- [ ] Surface physical model selections in run artifacts.
- [ ] Add approval-controlled deep escalation.

## Phase 4 — evaluation and evolution

- [ ] Build the versioned evaluation corpus.
- [ ] Add stage-level metrics and false-completion tracking.
- [ ] Add candidate proposal artifacts.
- [ ] Add sandbox comparison against the current version.
- [ ] Add human-approved promotion and rollback.
- [ ] Keep project-learned candidates project-local by default.

## Phase 5 — project overlays

- [ ] Add `.pi/orchestrator.yaml` project overrides.
- [ ] Add reusable task templates.
- [ ] Add project-local capability packs.
- [ ] Add three-member council presets.
- [ ] Add safe migration from changed configuration.

## Phase 6 — runtime portability

- [ ] Stabilize the AgentRuntime adapter interface.
- [ ] Document direct Pi provider behavior without Magpie.
- [ ] Prototype one non-Pi runtime adapter only after the Pi implementation is stable.

## Deferred until proven necessary

- graphical workflow editor;
- autonomous deployments;
- classifier-driven routing;
- multiple concurrent writers;
- distributed orchestration service;
- remote shared state;
- automatic infrastructure provisioning.

## Acceptance criteria for v1

1. An interrupted run resumes at the last valid stage.
2. Completed stages are not silently repeated.
3. Changed project documents invalidate only affected context or plans.
4. Read-only agents can run in parallel.
5. Exactly one Worker owns writes.
6. High-risk runs require approval.
7. Verification produces command-level evidence.
8. Local-only runs never silently use cloud fallback.
9. Token budget mode is visible before execution.
10. The final report is reproducible from saved artifacts.
