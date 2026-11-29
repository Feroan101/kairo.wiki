# Kairo

**An open-source, cloud-native platform for building, running, and managing AI agents.**

Kairo provides the infrastructure needed to take AI agents beyond simple model interactions. It brings together a native agent harness, centralized management, distributed workers, and isolated execution environments into one platform.

The goal is to make autonomous agents easier to build, deploy, coordinate, and operate, whether you're using cloud AI providers or local models.

## Why Kairo?

Building an agent is relatively straightforward. Running one reliably is a different problem.

Real-world agents need more than a model and a prompt. They need tools, permissions, execution environments, persistent state, lifecycle management, observability, and a way to interact with other agents.

Kairo aims to provide these capabilities as a unified, self-hostable platform rather than requiring developers to assemble and maintain the infrastructure themselves.

## Architecture

Kairo is built around four core components.

### 1. Control Plane

The central management layer.

It handles:
- User accounts and organizations
- Agent creation and configuration
- Provider connections and credentials
- Permissions and execution policies
- Execution lifecycle and history
- Coordination between platform components

The control plane manages agents. It does not directly execute their workloads.

### 2. Agent Harness

Kairo's native execution engine.

The harness is responsible for the actual agent execution cycle:
- Model interactions and reasoning
- ReAct-style execution
- Tool selection and invocation
- Permission enforcement
- Context and memory management
- Streaming, cancellation, and error handling
- Execution state and checkpoints

It provides a provider-independent interface for running agents.

### 3. Workers

Workers execute workloads assigned by the control plane.

They are responsible for:
- Receiving and claiming execution jobs
- Managing execution environments
- Launching and monitoring containers
- Reporting execution events and results
- Handling execution failures and lifecycle changes

This separates workload execution from centralized management and allows the platform to scale across multiple workers.

### 4. Runtime Environments

Each execution runs in an isolated environment.

Kairo uses container-based execution to provide separation between workloads, with configurable resource limits and security boundaries.

Agents can work with temporary or persistent workspaces depending on the workload.

## How It Works

A typical execution follows this path:

1. A user creates an agent and configures its model, tools, and permissions.
2. The user submits a task.
3. The control plane records the execution and coordinates dispatch.
4. A worker receives the job and provisions an isolated runtime.
5. The native harness starts the agent execution.
6. The agent interacts with its model and invokes permitted tools.
7. The worker reports events, execution status, and results.
8. The control plane makes execution history and results available to the user.

The control plane, worker, runtime, and harness each have distinct responsibilities.

## Model Providers

Kairo is designed to work across cloud and local model providers.

Supported integrations include:
- Google Gemini
- Anthropic Claude
- OpenAI
- Ollama

The harness uses a common provider interface so that agent execution logic does not depend on a particular model vendor.

## Design Principles

Kairo follows a few core principles:

- **Self-hostable:** Run Kairo on your own infrastructure.
- **Provider-independent:** Avoid tying agent execution to one model provider.
- **Isolated execution:** Run workloads in controlled environments.
- **Observable by design:** Make agent activity, tool calls, and execution states visible.
- **Modular architecture:** Keep management, execution, and runtime responsibilities separate.
- **Lightweight infrastructure:** Avoid unnecessary dependencies and premature complexity.
- **Extensible:** Build toward multi-agent coordination, shared memory, and additional integrations.

## Project Status

Kairo is being developed incrementally.

The native harness and foundational control-plane capabilities are implemented. Provider management is the latest completed control-plane milestone. Worker infrastructure, isolated distributed execution, and the user-facing platform are part of the remaining development roadmap.

See the repository's `docs/ROADMAP.md` for implementation progress.

## Get Involved

Kairo is open source and welcomes contributions.

- **Repository:** https://github.com/Feroan101/kairo
- **Issues:** https://github.com/Feroan101/kairo/issues
- **Discussions:** https://github.com/Feroan101/kairo/discussions

Before contributing, read the repository's `AGENTS.md` and relevant architecture and security documentation.

---

*Kairo is an attempt to make the infrastructure behind autonomous agents as accessible as the agents themselves.*