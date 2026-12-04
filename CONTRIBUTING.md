# Contributing

This repository is currently a design specification. Reviews are most useful when they identify:

- an interface that exposes unnecessary complexity;
- a state transition that cannot recover safely;
- a security or trust issue;
- a token-usage failure mode;
- a verification gap;
- a simpler implementation that preserves the decisions;
- a real workflow that the capability-composition model cannot represent.

## Proposing a change

1. Open an issue describing the problem and a concrete example.
2. State whether the change affects the generic engine or only a project overlay.
3. Update the relevant decision if the proposal changes a settled rule.
4. Keep runtime credentials, account details and project secrets out of examples.

## Design rules

- Keep the orchestrator interface small.
- Prefer deterministic state and routing before classifier calls.
- Keep parallel agents read-only unless isolation is explicit.
- Require evidence for completion.
- Avoid project-specific assumptions in the generic layer.
- Add no dependency until the implementation needs it.
