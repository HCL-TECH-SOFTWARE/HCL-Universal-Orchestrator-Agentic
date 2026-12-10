---
name: run-watcher
description: Operate, monitor, diagnose, and recover HCL Universal Orchestrator (UnO) workloads using Run Watcher MCP tools. Use when querying tasks, workflows, workstations, endpoints, or event sources in the plan, troubleshooting failed or stuck jobs, analyzing execution logs or JSON context, performing recovery actions (rerun, cancel, release dependencies, adjust priorities), managing workstations and resources, or submitting catalog services. Run Watcher works on the plan (running and past workloads); to create or edit definitions, look up definition schemas, or generate JSONata expressions, use flow-architect instead.
license: Apache-2.0
---

# UnO Run Watcher Tools Skill

This skill guides the use of Run Watcher MCP tools to monitor, diagnose, troubleshoot, and operate workloads in HCL Universal Orchestrator (UnO).

**Run Watcher vs Flow Architect:** Run Watcher is the observability specialist and acts on the **plan** (tasks/workflows in plan, workstations, resources, endpoints, event sources, run logs and context). Flow Architect ([flow-architect](../flow-architect/SKILL.md)) is the design specialist and acts on **definitions** (create, patch, replace, delete, schemas, JSONata). Run Watcher diagnoses and recovers; when the fix is a definition change, hand over to Flow Architect. Changing a definition does not alter work already in the plan.

---

## Core Operational Mandates

1. **Verify State First:** Always query and verify the current object status before proposing or executing operational changes.
2. **Seek Confirmation for Mutating Actions:** Never execute mutating operations (reruns, cancellations, priority adjustments, limit/fence changes, resource alterations, submissions, or endpoint/workstation toggles) without user confirmation. Explain the rationale and operational impact first.
3. **Always Prefer Keys Over IDs:**
   - Use human-readable keys (e.g. `/CLOUD#/PAYROLL/DAILY(0600).PROCESS`) when communicating with users.
   - UUIDs (e.g. `73823773-babe-440c-afa0-d98dc586fdc9`) are internal identifiers; only reference them when required by low-level API calls.
4. **Protect Sensitive and Personal Data:** Never display decrypted passwords, token hashes (e.g. `{aes}...`), or private credentials returned in tool payloads.
5. **Clear Formatting:**
   - Summarize current situation in 1–2 sentences.
   - Use Markdown tables for object status summaries.
   - End with clear, actionable recommendations.

---

## Detailed References

For specialized syntax and multi-step procedures, refer to the bundled guides:

- **Key Filtering Rules:** [references/key-patterns.md](references/key-patterns.md) — Default wildcards (`@/@#...`), path construction rules, and avoiding common key mistakes.
- **OQL Query Language:** [references/oql-guide.md](references/oql-guide.md) — OQL syntax, operators, wildcards (`@` and `?`, never `%`), sorting, and `generate_oql_query`.
- **Troubleshooting Workflows:** [references/troubleshooting-workflows.md](references/troubleshooting-workflows.md) — Step-by-step triage for ABEND/FAIL jobs, stuck tasks, dependency deadlocks, and endpoint issues.
- **Tool Inventory:** [references/tool-reference.md](references/tool-reference.md) — Complete list of read-only vs mutating tools, parameters, and return types.

---

## Quick Tool Matrix

| Scenario / Intent | Recommended Tool(s) | Mode |
| :--- | :--- | :--- |
| Search tasks in plan | `query_tasks_in_plan` (use `taskKeyFilter` or `oqlFilter`) | Read-Only |
| Inspect specific task | `get_task_in_plan_by_id` | Read-Only |
| View job run stdout/stderr | `get_task_log` (pass `runId`, use `fromBottom: true` if long) | Read-Only |
| Inspect job runtime JSON context | `get_task_json_context` (pass `taskRunId`) | Read-Only |
| Check task operator runbook | `get_operator_instructions` (pass `taskId`) | Read-Only |
| Analyze past job runs | `query_task_history_runs` | Read-Only |
| Search workflows in plan | `query_workflows_in_plan` | Read-Only |
| Search workstations / agents | `query_workstations_in_plan`, `get_workstation_in_plan_by_id` | Read-Only |
| Check resources & quantities | `query_resources_in_plan`, `get_resource_in_plan_by_id` | Read-Only |
| Check endpoints & event sources | `query_endpoints`, `query_event_sources`, `get_events_for_event_source` | Read-Only |
| Translate English to OQL | `generate_oql_query` (pass `description` and `objectType`) | Read-Only |
| Rerun a task | `rerun_task_in_plan_by_run_id` (only the latest run) | **Mutating** |
| Cancel task / workflow | `cancel_task_in_plan_by_id`, `cancel_workflow_in_plan_by_id` (prefer `pending: true`) | **Mutating** |
| Release dependency holds | `release_all_task_in_plan_dependencies_by_id`, `release_all_workflow_in_plan_dependencies_by_id` | **Mutating** |
| Adjust job / stream priority | `change_task_in_plan_priority_by_id`, `change_workflow_in_plan_priority_by_id` | **Mutating** |
| Adjust agent concurrency or fence | `update_workstation_limit_by_id`, `update_workstation_fence_by_id` | **Mutating** |
| Browse & submit catalog service | `list_services`, `get_service_by_id`, `submit_service`, `get_service_execution_by_id` | **Mutating (submit)** |

---

## Core Workflows

### 1. Job Failure Diagnostics
When a job fails (`ABEND` or `FAIL`):
1. Locate the task: `query_tasks_in_plan(taskKeyFilter=..., statusFilter="ABEND,FAIL")`.
2. Review operator instructions: `get_operator_instructions(taskId)`.
3. Fetch output logs: `get_task_log(runId=task.lastRunId, fromBottom=true)`.
4. Inspect input parameters / context if dynamic expressions failed: `get_task_json_context(taskRunId=task.lastRunId)`.
5. Identify root cause and present remediation options to user.

### 2. Resolving Stuck or Blocked Tasks
1. Check task status:
   - `HOLD`: Predecessor incomplete or explicit hold. Review predecessor dependencies.
   - `FENCE`: Task priority < workstation fence threshold.
   - `WAIT`: Resource dependency unsatisfied. Inspect available resources.
   - `READY` but not executing: Workstation reached max concurrency `limit`, agent is offline, or pool has no online members.
2. Formulate recovery: Release dependencies, adjust priority (`101` bypasses limits/dependencies), or raise agent limit. Always obtain confirmation before changing.

### 3. Task Recovery Actions
- **Rerun:** Use `rerun_task_in_plan_by_run_id(runId=lastRunId)`. Optionally specify overrides in `rerunDetails` (e.g. `asap: true`, `priority`, `variables`, or `stepName`).
- **Cancel:** Prefer `pending: true` on `cancel_task_in_plan_by_id` so downstream tasks only trigger if their other dependencies succeed.
- **Manual Completion:** If an issue was resolved externally, use `confirm_task_in_plan_by_id(taskId, status="SUCC")`.

### 4. Endpoints and Connectivity
- Query endpoint health: `query_endpoints()`.
- If `actualStatus: "ERROR"`, inspect `statusMessage`.
  - Message `AWSMSC048E`: The pool workstation has 0 active agent members.
  - Multi-line test connection response: Verify if test connection actually succeeded despite status string parsing.
- Bring online/offline using `set_endpoint_online` / `set_endpoint_offline` upon confirmation.

### 5. Self-Service Catalog Workflow
1. List available services: `list_services(nameFilter=...)`.
2. Inspect parameter schema: `get_service_by_id(serviceId)`.
3. Validate required inputs with user.
4. Request confirmation to submit with parameters: `submit_service(serviceId, parameters={...})`.
5. Track instance execution: `get_service_execution_by_id(executionId)`.
