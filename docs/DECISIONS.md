# Final Decisions

## D1. Build one reusable orchestrator

The design is generic and reusable across repositories. Project-specific behavior is supplied later through project documents and runtime-specific overrides. Pi is the first planned adapter, not part of the project's identity.

## D2. Use a small permanent agent set

Permanent roles are Context Reader, Architect, Planner, Worker, Reviewer, Verifier and Chairman. Domain expertise is composed from capability packs rather than encoded as dozens of fixed agents.

## D3. Activate agents dynamically

The available specialist catalog may be large, but a task activates only the capabilities that materially affect its plan, review or verification.

## D4. Keep one writer

One Worker owns repository writes for a run. Read-only discovery and review may run in parallel. Multiple writers require isolated worktrees and are deferred.

## D5. Read documents before asking questions

The orchestrator reads project requirements and architecture documentation first. It asks only blocking questions whose answers materially change the plan.

## D6. No mandatory kickoff command

First use initializes project state automatically. Later tasks reuse document fingerprints and project state. Kickoff is not rerun unless the project identity or core documentation is invalidated.

## D7. Persist workflow state outside the repository

Runtime logs, checkpoints and model outputs live under `~/.local/state/pi-orchestrator/`. Project-owned configuration and reusable prompt/agent definitions may live under the repository's `.pi/` directory.

## D8. Resume from the last valid stage

Every transition is persisted. Resume compares the saved repository/document fingerprints with current state, then continues, reconciles or blocks. It does not restart completed stages by default.

## D9. Plan before implementation

All non-trivial changes produce a plan, acceptance criteria and verification contract before the Worker edits files.

## D10. Verification is explicit

“Verify the task” is not sufficient. The Planner creates concrete checks such as tests, endpoint behavior, query-plan checks, migration rollback, accessibility checks or deployment health checks.

## D11. Use a three-member council

The council is reserved for important design decisions and uses three task-appropriate perspectives plus a Chairman. Routine implementation does not invoke a council.

## D12. Separate orchestration from routing

Pi owns agent execution and durable workflow state. Magpie owns models, providers, accounts, logical model groups and fallbacks. Skills and capability packs own methodology.

## D13. Use logical model groups

Agents target `orch-fast`, `orch-build` or `orch-deep`; physical models may change without rewriting agent definitions. Deep models require risk or conflict justification.

## D14. Default to Standard budget

Standard mode normally permits two concurrent calls and up to two relevant reviewers. Economy and Critical modes are explicit alternatives.

## D15. Avoid Astra in the initial mapping

The initial model-group design will not depend on Astra. Concrete group membership is deferred until real allowance, latency and quality tests are recorded.

## D16. Ship Markdown-first, customize later

The first usable version builds on Pi's shipped subagent extension and Markdown definitions. A larger custom TUI or visual workflow editor is deferred until actual use proves it necessary.

## D17. Evaluate the whole system

Measure acceptance pass rate, issue recall, review precision, false completion, resume reliability, latency and token efficiency against simpler baselines. Agent count alone is not a success metric.

## D18. Evolution is versioned and supervised

The orchestrator may propose and benchmark prompt, capability and routing improvements, but live policy does not silently self-modify. Promotion is versioned, evaluated, canaried and reversible.

## D19. Pi is the first runtime, not the conceptual limit

The first executable adapter targets Pi. The architecture and schemas remain portable, while other runtimes require explicit execution, trust, tool-policy and state adapters.

## D20. Keep the project name runtime-neutral

The public repository is named `multi-agent-orchestration`. Runtime-specific implementation details belong in adapters and installation documentation, not in the project name.

## Rejected alternatives

### One fixed agent for every domain

Rejected because tasks cross domains and the resulting fan-out wastes tokens. Capability composition is more reusable.

### Skill-only orchestration

Rejected as the execution engine because a skill does not reliably provide process isolation, cancellation, durable state or concurrency control.

### Magpie-only orchestration

Rejected because Magpie routes models and accounts; it is not the workflow state machine.

### Multiple concurrent writers

Deferred because conflicting edits are a larger immediate risk than the speed benefit. Add worktree-based writers only after the one-writer workflow is proven.

### Always use the strongest model

Rejected because discovery and checklist review do not justify the latency and allowance cost. Escalation should be explicit.

### Store all logs in the repository

Rejected because logs may be large or sensitive and are easy to commit accidentally. Keep runtime state under XDG state storage.
