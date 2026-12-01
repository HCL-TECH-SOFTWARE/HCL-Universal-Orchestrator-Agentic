# HCL Universal Orchestrator Agentic

Agent Skills and MCP (Model Context Protocol) server definitions that let AI coding agents (e.g., GitHub Copilot) design, operate, monitor, and troubleshoot **HCL Universal Orchestrator (UnO)** workloads through natural-language interaction.

## Overview

This repository packages two complementary skills that connect an AI agent to UnO via dedicated MCP servers:

| Skill | MCP Server | Role | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| [`uno-nova`](skills/uno-nova/SKILL.md) | **Nova** | Design-time: author and edit definitions | Create/patch/replace/delete task definitions, workflows, calendars, workstations, variable tables, credentials; inspect schemas; generate JSONata expressions |
| [`uno-orion`](skills/uno-orion/SKILL.md) | **Orion** | Observability/operations: act on the live plan | Diagnose failed/stuck tasks, inspect logs and run context, rerun/cancel tasks, release dependencies, adjust priorities, manage workstations and endpoints |

Nova works on **definitions** (what is modeled and will run). Orion works on the **plan** (what is currently running or has run). Each skill documents when to use it and when to hand off to the other.

## Repository Structure

```
.
├── mcp_config.json     # MCP server endpoints for Nova and Orion (streamable HTTP)
├── mcp_unsafe.json      # Alternative config for local/dev use with self-signed certificates
├── skills/
│   ├── uno-nova/        # Nova skill: SKILL.md + detailed reference guides
│   └── uno-orion/       # Orion skill: SKILL.md + detailed reference guides
└── LICENSE
```

Each skill folder contains a `SKILL.md` entry point plus a `references/` directory with in-depth guides (tool inventories, editing workflows, key/OQL filtering rules, troubleshooting procedures).

## Prerequisites

- An AI agent/client that supports Agent Skills and the Model Context Protocol (e.g., GitHub Copilot in VS Code).
- Network access to an HCL Universal Orchestrator environment exposing the Nova and Orion MCP gateways.

## Getting Started

1. Clone this repository.
2. Point your agent's MCP configuration at [`mcp_config.json`](mcp_config.json), updating the `url` values for the `uno-nova` and `uno-orion` servers to match your UnO gateway endpoints.
   - For local development against an endpoint with a self-signed TLS certificate, use [`mcp_unsafe.json`](mcp_unsafe.json) instead, which relays through `mcp-remote` with certificate validation disabled. **Do not use this configuration in production.**
3. Ensure your agent loads the skills under [`skills/`](skills); it selects `uno-nova` or `uno-orion` automatically based on the task description.
4. Interact with your agent using natural language (e.g., "show me ABEND tasks today" or "create a new calendar for the DAILY workflow").

## License

Licensed under the [Apache License 2.0](LICENSE).
