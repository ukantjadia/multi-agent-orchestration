# Adoption and Installation

## Current status

This repository is currently a strategy and starter specification, not a finished Pi package. A user can adopt the workflow manually today; the roadmap describes the future installable extension.

## Prerequisites

- Pi coding agent 1.7.0 or newer.
- Git.
- At least one configured model provider.
- Optional: Magpie for model groups, provider routing and fallbacks.

## Review the design

```bash
git clone https://github.com/ukantjadia/pi-multi-agent-orchestration.git
cd pi-multi-agent-orchestration
```

Read:

```text
README.md
docs/DECISIONS.md
docs/ARCHITECTURE.md
docs/WORKFLOWS.md
docs/AGENTS-AND-CAPABILITIES.md
docs/TOKEN-BUDGETS.md
```

## Use the starter configuration in a project

From the target project root:

```bash
mkdir -p .pi
cp /path/to/orchestration/templates/project-config.example.yaml .pi/orchestrator.yaml
```

Edit the copied file for project-specific document patterns, approval behavior and budget defaults.

The example files are intentionally declarative. They become executable when the planned orchestrator extension is installed.

## Install Pi's shipped subagent example for experimentation

Pi 1.7.0 includes a reference subagent extension. Its exact installed path depends on the Pi release. Locate it under:

```text
<pi-install>/node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent/
```

Copy `index.ts` and `agents.ts` into:

```text
~/.pi/agent/extensions/subagent/
```

Copy its sample agent Markdown files into:

```text
~/.pi/agent/agents/
```

Copy its sample prompt Markdown files into:

```text
~/.pi/agent/prompts/
```

Run `/reload` in Pi or restart Pi. This provides isolated child Pi processes with single, parallel and chained execution. It does **not** yet provide the durable state machine specified by this repository.

## Optional Magpie setup

Magpie can provide logical model groups and a persistent gateway:

```bash
magpie daemon install --no-web
magpie daemon status
magpie healthcheck
```

Create or later map these logical groups in Magpie:

```text
group/orch-fast
group/orch-build
group/orch-deep
```

Do not put credentials in this repository.

## Project documents

The orchestrator is designed to consume existing project documents rather than require a universal questionnaire. Keep product, architecture, operational and acceptance information in version-controlled project documentation.

## Security

Project-local `.pi/agents` and `.pi/prompts` are repository-controlled instructions. Review them before granting Pi project trust, especially in repositories from other people.

## Future one-command installation

The intended finished experience is a Pi package or installer that adds the extension, commands, schema and default capability packs. That implementation does not exist yet; see [`ROADMAP.md`](ROADMAP.md).
