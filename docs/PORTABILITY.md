# Runtime and Provider Portability

The strategy is runtime-agnostic at the design level. The first implementation target is Pi because Pi already supports extensions, project trust, custom tools, prompt templates and isolated subprocess-based subagents.

## With Pi and Magpie

This is the primary planned setup:

```text
Pi orchestrator → Magpie gateway → configured providers/models
```

Magpie supplies logical model groups, account/provider selection and fallbacks. Pi owns orchestration state and tools.

## With Pi but without Magpie

Supported in principle and expected in the first implementation.

Agents can reference providers configured directly in Pi. The model-policy adapter resolves `fast`, `build` and `deep` to direct Pi model IDs.

Limitations compared with Magpie may include less centralized account routing, group management and fallback policy.

## With Magpie but without Pi

Magpie can route models for another compatible client, but this repository's planned workflow engine will not run because its extension, commands, trust model and state integration target Pi.

A separate runtime adapter is required.

## Without Pi and without Magpie

The documents, state machine, capability model, run cards and evaluation strategy remain reusable. There is no ready-to-run implementation.

Another runtime must provide adapters for:

```typescript
interface AgentRuntime {
  runAgent(request): Promise<AgentResult>
  runParallel(requests): Promise<AgentResult[]>
  cancel(runId): Promise<void>
  describeModels(): Promise<ModelInfo[]>
}

interface ToolPolicy {
  grant(role, requestedTools): EffectiveTools
}

interface ProjectTrust {
  isTrusted(projectRoot): Promise<boolean>
  confirmProjectInstructions(projectRoot): Promise<boolean>
}
```

It must also preserve isolated context, cancellation, bounded outputs and usage metadata.

## Provider requirements

A model provider is usable when the runtime can reliably supply:

- sufficient context for the assigned role;
- structured or predictable text output;
- tool calls when the role needs tools;
- cancellation;
- model identity and usage metadata where available;
- stable error reporting;
- privacy behavior compatible with the run policy.

A provider does not need to be OpenAI-compatible if the runtime has an adapter for its protocol.

## Local models

Local models are appropriate for private context and bounded tasks when their tool use and context handling pass evaluation. A local-only run must fail clearly rather than silently fall back to cloud.

## Other agent runtimes

Potential future adapters may target Claude Code, Codex, OpenCode or a custom server. They should reuse the orchestration interface rather than copy workflow logic into each integration.

## Portability boundary

Portable today:

- decisions;
- state machine;
- run-card schema;
- capability-pack design;
- verification contracts;
- token policy;
- evaluation and evolution methodology.

Pi-specific today:

- planned extension commands;
- project trust integration;
- shipped subagent implementation pattern;
- prompt-template and agent discovery paths;
- TUI approval experience.
