# Documentation

This directory contains the complete design. The root README is intentionally short and links here instead of repeating every detail.

## Recommended reading order

1. [`DECISIONS.md`](DECISIONS.md) — what is settled and what was rejected.
2. [`ARCHITECTURE.md`](ARCHITECTURE.md) — modules, interfaces, state and recovery.
3. [`WORKFLOWS.md`](WORKFLOWS.md) — how a task starts, proceeds and finishes.
4. [`AGENTS-AND-CAPABILITIES.md`](AGENTS-AND-CAPABILITIES.md) — how roles gain task-specific expertise.
5. [`TOKEN-BUDGETS.md`](TOKEN-BUDGETS.md) — how allowance and model usage remain controlled.
6. [`EVALUATION.md`](EVALUATION.md) — how accuracy, reliability, cost and regressions are measured.
7. [`EVOLUTION.md`](EVOLUTION.md) — how the system proposes and validates improvements.
8. [`PORTABILITY.md`](PORTABILITY.md) — use with Magpie, direct providers or another runtime.
9. [`LIMITATIONS.md`](LIMITATIONS.md) — what the design cannot currently guarantee.
10. [`INSTALLATION.md`](INSTALLATION.md) — adoption and experimentation.
11. [`ROADMAP.md`](ROADMAP.md) — implementation order.

## Design status

| Area | Status |
|---|---|
| Architecture and decisions | Documented |
| Example configuration and run cards | Documented |
| Durable Pi extension | Not implemented |
| Automated evaluation harness | Planned |
| Controlled evolution loop | Planned |
| Magpie model groups | Not benchmarked or configured |
| Non-Pi runtime adapters | Not implemented |

## Terminology

- **Agent:** an isolated role invocation with instructions, model policy and tools.
- **Capability pack:** reusable technical expertise composed into an agent for one task.
- **Run:** one durable orchestration instance for one task.
- **Run card:** the visible plan for agents, capabilities, verification, budget and approval.
- **Verification contract:** concrete checks that determine `PASS`, `CONDITIONAL` or `BLOCKED`.
- **Evolution candidate:** a proposed prompt, capability, routing or policy change evaluated outside the live path.
