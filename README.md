# HCL Universal Orchestrator Agentic

Agent Skills and MCP (Model Context Protocol) server definitions that let external AI agents (e.g. Claude, GitHub Copilot, Google Antigravity, IBM Bob) design, operate, monitor, and troubleshoot **HCL Universal Orchestrator (UnO)** workloads through natural-language interaction.

## Overview

This repository packages two complementary skills that connect an AI agent to UnO via dedicated MCP servers:

| Skill | MCP Server | Role | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| [`flow-architect`](skills/flow-architect/SKILL.md) | **Flow Architect** | Design-time: author and edit definitions | Create/patch/replace/delete task definitions, workflows, calendars, workstations, variable tables, credentials; inspect schemas; generate JSONata expressions |
| [`run-watcher`](skills/run-watcher/SKILL.md) | **Run Watcher** | Observability/operations: act on the live plan | Diagnose failed/stuck tasks, inspect logs and run context, rerun/cancel tasks, release dependencies, adjust priorities, manage workstations and endpoints |

Flow Architect works on **definitions** (what is modeled and will run). Run Watcher works on the **plan** (what is currently running or has run). Each skill documents when to use it and when to hand off to the other.

## Repository Structure

```
.
├── mcp_config.json           # MCP server endpoints for Flow Architect and Run Watcher (streamable HTTP)
├── mcp_unsafe.json           # Alternative config for local/dev use with self-signed certificates
├── skills/
│   ├── flow-architect/   # Flow Architect skill: SKILL.md + detailed reference guides
│   └── run-watcher/      # Run Watcher skill: SKILL.md + detailed reference guides
└── LICENSE
```

Each skill folder contains a `SKILL.md` entry point plus a `references/` directory with in-depth guides (tool inventories, editing workflows, key/OQL filtering rules, troubleshooting procedures).

## Prerequisites

- An AI agent/client that supports Agent Skills and the Model Context Protocol (e.g., GitHub Copilot in VS Code).
- Network access to an HCL Universal Orchestrator environment exposing the Flow Architect and Run Watcher MCP gateways.

## Getting Started

1. Clone this repository.
2. Point your agent's MCP configuration at [`mcp_config.json`](mcp_config.json), updating the `url` values for the `flow-architect` and `run-watcher` servers to match your UnO gateway endpoints.
   - For local development against an endpoint with a self-signed TLS certificate, use [`mcp_unsafe.json`](mcp_unsafe.json) instead, which relays through `mcp-remote` with certificate validation disabled. **Do not use this configuration in production.**
3. Ensure your agent loads the skills under [`skills/`](skills); it selects `flow-architect` or `run-watcher` automatically based on the task description.
4. Interact with your agent using natural language (e.g., "show me ABEND tasks today" or "create a new calendar for the DAILY workflow").

## License

Licensed under the [Apache License 2.0](LICENSE).
