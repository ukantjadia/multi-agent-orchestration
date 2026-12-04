# Adoption and Installation

## Current status

This repository is a strategy and starter specification, not a finished Pi package. Cloning it gives you the documentation and example configuration; it does not install a working durable orchestrator yet.

The future package should provide one-command installation. Until then, users can review the design, copy the project configuration and experiment with Pi's shipped subagent example.

## Supported environments

| Environment | Current use |
|---|---|
| Linux | Pi and the documentation/starter configuration work; primary development target |
| macOS | Pi and the documentation/starter configuration work; expected first-version target |
| Windows | Pi and the documentation/starter configuration work in PowerShell; first extension must be tested for Windows process and path behavior |
| WSL | Follow Linux instructions inside the distribution; Windows and WSL filesystems have different paths and performance characteristics |
| Without Pi | Documentation and schemas are reusable, but no working orchestrator is supplied |

## 1. Install Pi

Pi requires Node.js 22.19 or newer, but its official installers can install the required runtime.

### Linux and macOS

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

### Windows PowerShell

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

### Alternative npm installation

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Verify:

```bash
pi --version
```

Open Pi in the project it should work on:

```bash
cd /path/to/project
pi
```

On Windows PowerShell:

```powershell
Set-Location C:\path\to\project
pi
```

Use `/login` inside Pi to configure a supported subscription or API key.

## 2. Clone this strategy repository

The repository can live anywhere. It does not need to be inside Pi's configuration directory.

### Linux and macOS

```bash
git clone https://github.com/ukantjadia/pi-multi-agent-orchestration.git
cd pi-multi-agent-orchestration
```

Example locations:

```text
~/src/pi-multi-agent-orchestration
~/projects/pi-multi-agent-orchestration
```

### Windows PowerShell

```powershell
git clone https://github.com/ukantjadia/pi-multi-agent-orchestration.git
Set-Location .\pi-multi-agent-orchestration
```

Example location:

```text
C:\Users\YOUR_NAME\Projects\pi-multi-agent-orchestration
```

## 3. Copy the starter configuration into a project

The target project owns `.pi/orchestrator.yaml`.

### Linux and macOS

From the target project root:

```bash
mkdir -p .pi
cp /path/to/pi-multi-agent-orchestration/templates/project-config.example.yaml .pi/orchestrator.yaml
```

### Windows PowerShell

From the target project root:

```powershell
New-Item -ItemType Directory -Force .pi | Out-Null
Copy-Item C:\path\to\pi-multi-agent-orchestration\templates\project-config.example.yaml .pi\orchestrator.yaml
```

Edit the copied file for document patterns, approvals, privacy, concurrency and budget defaults.

The file is currently declarative documentation. It becomes executable when the planned extension implements its schema.

## Pi configuration locations

Pi's default user configuration directory is conceptually `~/.pi/agent` on every supported OS.

| OS | Default path |
|---|---|
| Linux | `/home/NAME/.pi/agent` |
| macOS | `/Users/NAME/.pi/agent` |
| Windows | `C:\Users\NAME\.pi\agent` |

Override it with:

```text
PI_CODING_AGENT_DIR
```

Planned global extension resources will live under:

```text
<PI_CODING_AGENT_DIR>/extensions/
<PI_CODING_AGENT_DIR>/agents/
<PI_CODING_AGENT_DIR>/prompts/
<PI_CODING_AGENT_DIR>/skills/
```

Project-specific resources live in the repository:

```text
<project>/.pi/agents/
<project>/.pi/prompts/
<project>/.pi/orchestrator.yaml
```

Project-local instructions must be reviewed before granting project trust.

## 4. Experiment with Pi's shipped subagent example

Pi 1.7.0 includes a reference subagent extension inside its installation. Locate:

```text
node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent/
```

Copy its `index.ts` and `agents.ts` into:

```text
<PI_CODING_AGENT_DIR>/extensions/subagent/
```

Copy the sample agent Markdown files into:

```text
<PI_CODING_AGENT_DIR>/agents/
```

Copy the sample prompt Markdown files into:

```text
<PI_CODING_AGENT_DIR>/prompts/
```

Run `/reload` in Pi or restart Pi.

This provides isolated child Pi processes with single, parallel and chained execution. It does **not** provide the durable state machine, run cards, resume reconciliation, evaluation or evolution described by this repository.

## Optional Magpie routing

Magpie is optional. Pi can use direct providers without it.

Where supported, Magpie can provide logical model groups and a persistent gateway:

```bash
magpie daemon install --no-web
magpie daemon status
magpie healthcheck
```

If a daemon integration is unavailable on an operating system, run the Magpie application or `magpie serve` using that platform's normal startup mechanism. This repository does not install or manage Magpie.

Planned logical groups are:

```text
group/orch-fast
group/orch-build
group/orch-deep
```

Do not put provider credentials in this repository or project configuration.

## Planned runtime-state locations

The implementation should use operating-system-appropriate local state storage:

| OS | Planned default |
|---|---|
| Linux | `$XDG_STATE_HOME/pi-orchestrator`, or `~/.local/state/pi-orchestrator` |
| macOS | `~/Library/Application Support/pi-orchestrator` |
| Windows | `%LOCALAPPDATA%\pi-orchestrator` |

This runtime directory contains checkpoints, run cards, event logs and verification artifacts. It should not be committed to Git.

## Using another model provider

Magpie is not required. The future model-policy adapter should map the logical tiers to models configured directly in Pi:

```text
fast  → inexpensive discovery/review model
build → normal planning and implementation model
deep  → high-risk architecture or conflict-resolution model
```

A provider must be tested for context, tool calls, cancellation, errors and privacy behavior. See [`PORTABILITY.md`](PORTABILITY.md).

## Using another agent runtime

Without Pi, this repository is not directly installable. Another runtime must implement the AgentRuntime, ToolPolicy, ProjectTrust, state and verification adapters described in [`PORTABILITY.md`](PORTABILITY.md).

## Uninstallation today

Because there is no released orchestrator package, remove only what you copied:

- delete `.pi/orchestrator.yaml` from a project if it is not needed;
- remove copied experimental subagent files from the Pi user directories;
- remove the cloned strategy repository.

Do not delete the entire Pi configuration directory unless you intend to remove all Pi customizations and credentials.

## Future one-command installation

The intended release experience is a Pi package or installer that adds:

- the orchestrator extension;
- state schema and migrations;
- commands;
- generic agents;
- capability packs;
- validation;
- evaluation fixtures;
- uninstall support.

That implementation does not exist yet. See [`ROADMAP.md`](ROADMAP.md) and [`LIMITATIONS.md`](LIMITATIONS.md).
