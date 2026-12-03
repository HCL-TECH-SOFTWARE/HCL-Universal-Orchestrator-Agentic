# UnO Run Watcher MCP Tool Reference

Comprehensive reference of available tools in the `mcp_run-watcher` namespace, categorized by domain and operational safety.

---

## Safety Classifications

- **Read-Only (Safe):** Queries, log fetches, inspect calls. Can be run autonomously without prior confirmation.
- **Mutating (Impactful):** Reruns, cancellations, status changes, priority adjustments, limit/fence changes, and submissions. **Always seek user confirmation before executing.**

---

## 1. Workflows (Job Streams) in Plan

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_workflows_in_plan` | Read-Only | Search workflows by key, status, or OQL. | `workflowKeyFilter`, `statusFilter`, `oqlFilter`, `limit`, `offset` |
| `get_workflow_in_plan_by_id` | Read-Only | Get full details of a plan workflow. | `workflowId` |
| `get_workflow_definition_submit_info` | Read-Only | Retrieve required submission variables for a workflow definition. | `workflowKeyFilter`, `oqlFilter`, `limit` |
| `submit_workflow` | **Mutating** | Submit a workflow into the plan. | `workflowDefinitionId`, `variables`, `startTime` (ISO-8601 UTC) |
| `cancel_workflow_in_plan_by_id` | **Mutating** | Cancel workflow. | `workflowId`, `pending` (default `true`) |
| `change_workflow_in_plan_priority_by_id` | **Mutating** | Update workflow priority (0–101). | `workflowId`, `priority` |
| `release_all_workflow_in_plan_dependencies_by_id` | **Mutating** | Release all dependencies for a workflow. | `workflowId` |

---

## 2. Tasks (Jobs) in Plan

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_tasks_in_plan` | Read-Only | Search tasks by key, status, or OQL. | `taskKeyFilter`, `statusFilter`, `oqlFilter`, `limit`, `offset` |
| `get_task_in_plan_by_id` | Read-Only | Get full details of a task in the plan. | `taskId` |
| `get_task_log` | Read-Only | Retrieve stdout/stderr execution log for a task run. | `runId`, `fromBottom`, `maxLines` (up to 1000), `regex`, `startFrom` |
| `get_task_json_context` | Read-Only | Retrieve JSON execution context, inputs, and evaluated variables. | `taskRunId` |
| `get_operator_instructions` | Read-Only | Retrieve operator runbook / remediation instructions. | `taskId` |
| `query_task_history_runs` | Read-Only | Query historical runs across tasks. | `oqlFilter`, `includeContext`, `limit`, `offset` |
| `submit_task` | **Mutating** | Submit an ad-hoc task into the plan. | `taskKey`, `alias`, `startTime` (ISO-8601 UTC) |
| `rerun_task_in_plan_by_run_id` | **Mutating** | Rerun the latest run of a task. | `runId`, `rerunDetails` (priority, stepName, variables, workstation) |
| `kill_task_in_plan_by_id` | **Mutating** | Terminate an actively executing task. | `taskId` |
| `cancel_task_in_plan_by_id` | **Mutating** | Cancel task. | `taskId`, `pending` (default `true`) |
| `confirm_task_in_plan_by_id` | **Mutating** | Manually confirm `SUCC` or `ABEND` status. | `taskId`, `status` (`SUCC` or `ABEND`), `outputConditions` |
| `change_task_in_plan_priority_by_id` | **Mutating** | Change task priority (0–101). | `taskId`, `priority` |
| `release_all_task_in_plan_dependencies_by_id` | **Mutating** | Release dependencies holding the task. | `taskId` |

---

## 3. Workstations (Agents)

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_workstations_in_plan` | Read-Only | Search workstations and pools. | `workstationKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_workstation_in_plan_by_id` | Read-Only | Get workstation details, state, limit, fence. | `workstationId` |
| `set_workstation_online` | **Mutating** | Bring workstation online to process jobs. | `workstationId` |
| `set_workstation_offline` | **Mutating** | Take workstation offline. | `workstationId` |
| `update_workstation_limit_by_id` | **Mutating** | Set maximum concurrent jobs (`limit >= 0`). | `workstationId`, `limit` |
| `update_workstation_fence_by_id` | **Mutating** | Set priority threshold fence (`fence >= 0`). | `workstationId`, `fence` |

---

## 4. Resources

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_resources_in_plan` | Read-Only | Query resource definitions and availability. | `resourceKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_resource_in_plan_by_id` | Read-Only | Get specific resource in plan. | `resourceId` |
| `update_resource_quantity_by_id` | **Mutating** | Update available resource quantity. | `resourceId`, `quantity` |

---

## 5. Endpoints & Event Sources

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_endpoints` | Read-Only | Query endpoint configurations and status. | `endpointKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_endpoint_by_id` | Read-Only | Get specific endpoint definition and health. | `endpointId` |
| `set_endpoint_online` | **Mutating** | Set endpoint online. | `endpointId` |
| `set_endpoint_offline` | **Mutating** | Set endpoint offline. | `endpointId` |
| `query_event_sources` | Read-Only | Query event sources. | `eventSourceKeyFilter`, `oqlFilter`, `limit`, `offset` |
| `get_event_source_by_id` | Read-Only | Get event source details. | `eventSourceId` |
| `get_events_for_event_source` | Read-Only | Retrieve captured events. | `eventSourceId`, `from`, `to`, `triggering` |
| `set_event_source_online` | **Mutating** | Set event source online. | `eventSourceId` |
| `set_event_source_offline` | **Mutating** | Set event source offline. | `eventSourceId` |

---

## 6. Self-Service Catalog

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `list_services` | Read-Only | List published catalog services. | `nameFilter`, `tagFilter`, `oqlFilter`, `limit`, `offset` |
| `get_service_tags` | Read-Only | Get all available service tags. | None |
| `get_service_by_id` | Read-Only | Inspect service definition and input parameters schema. | `serviceId` |
| `submit_service` | **Mutating** | Launch catalog service with parameters. | `serviceId`, `parameters` (JSON object), `startTime` |
| `get_service_execution_by_id` | Read-Only | Monitor service instance execution. | `executionId` |

---

## 7. Event Subscriptions & Monitoring

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `subscribe_to_task_status_changes` | Safe | Subscribe to task lifecycle events (sends system messages). | `taskId` or `taskKey` |
| `subscribe_to_workflow_status_changes` | Safe | Subscribe to workflow lifecycle events. | `workflowId` or `workflowKey` |
| `unsubscribe_from_workload_updates` | Safe | Cancel an active subscription. | `subscriptionId` |
| `register_wakeup_timer` | Safe | Set a delay timer to re-awaken agent. | `delaySeconds` |

> **Note on Subscriptions:** Immediately query and report current object status after subscribing to avoid missing events during setup.

---

## 8. Utility & Context Helpers

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `generate_oql_query` | Read-Only | Translates plain English into valid OQL expression. | `description`, `objectType` |
| `fetch_view_context` | Read-Only | Retrieves current screen/view context from user's UI. | None |
| `convert_to_local_date_time` | Read-Only | Converts UTC ISO-8601 Instant to local time in specified time zone. | `instant`, `timeZone` |
