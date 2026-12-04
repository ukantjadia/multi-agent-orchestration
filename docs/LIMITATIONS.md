# Limitations

## The implementation does not exist yet

This repository currently defines a strategy, schemas and roadmap. It is not an installable orchestrator and does not execute agents by itself.

## Initial implementation is Pi-specific

The strategy is portable, but the first executable version will depend on Pi's extension interface, trust model, templates and subprocess behavior. Other runtimes require adapters.

## Cross-platform behavior is not yet validated

Linux is the primary development environment. Pi itself supports Linux, macOS and Windows, but the future orchestrator must separately test child-process cancellation, file locking, atomic state writes, path handling, shell commands and permissions on each operating system. Documentation support does not mean the unfinished extension is already cross-platform.

## Multi-agent output is not automatically accurate

Several agents can repeat the same false assumption, especially when they share a model family or context. Verification evidence remains necessary.

## Evaluation cannot prove correctness for every project

A benchmark corpus measures representative behavior, not every production condition. Security, data migrations, distributed systems and UI quality still require appropriate human review.

## Token and allowance use can grow quickly

Parallel agents multiply context and output. Budget modes and bounded artifacts reduce usage but cannot eliminate provider limits or subscription throttling.

## Provider behavior varies

Models differ in tool reliability, context handling, latency, reasoning controls and error behavior. Logical groups need local evaluation before use.

## Resume has reconciliation limits

If a repository changes substantially while a run is paused, the system may need to re-plan or block. Safe resume cannot always preserve prior work automatically.

## One writer limits throughput

The one-writer rule favors consistency over maximum parallel implementation speed. Multiple writers require isolated worktrees, merge policy and conflict handling, which are deferred.

## Verification depends on the project

The orchestrator can execute declared checks, but a project with weak tests, missing fixtures or inaccessible infrastructure cannot obtain strong evidence automatically.

## UI evaluation needs visual tooling

Source review alone cannot establish visual accuracy. Screenshot capture, browser automation, accessibility tooling and references are required for strong UI verification.

## Production operations remain controlled

The initial design does not autonomously deploy, change infrastructure, rotate secrets or perform destructive production operations.

## Automated evolution is supervised

The system may propose and benchmark improvements, but safety, permissions, privacy and production policy do not silently self-modify.

## State storage is local

The planned first version stores state on one machine using an OS-appropriate state directory. Shared/distributed state, team locking and remote continuation are deferred. Moving a paused run between Linux, macOS and Windows is not part of the first version.

## Logs may contain sensitive project context

Even without credentials, plans, file names and findings may be sensitive. State retention, permissions and deletion controls must be implemented and documented.

## Capability selection may miss a concern

Deterministic rules can fail to activate a relevant capability. Evaluation should track missed concerns, and users must be able to amend the run card before approval.

## No guaranteed cost estimate

Providers expose different accounting and subscription allowances. Estimated calls and tiers are more reliable than a universal currency estimate.
