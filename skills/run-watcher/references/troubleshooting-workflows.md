# UnO Run Watcher Diagnostic and Troubleshooting Workflows

Systematic procedural workflows for diagnosing, troubleshooting, and recovering workloads orchestrated by HCL Universal Orchestrator (UnO).

---

## 1. Failed or ABEND Task Diagnostic Workflow

Follow these steps sequentially to isolate root cause and determine the appropriate recovery:

```
[Query Task Details] ──> [Operator Instructions] ──> [Task Execution Log] ──> [JSON Context] ──> [Workstation/Agent Check] ──> [Recovery Action]
```

### Step 1: Query Task Execution Details
Retrieve task metadata to capture current status, return code, error code, active workstation, and `runId`:
- Tool: `get_task_in_plan_by_id(taskId)` or `query_tasks_in_plan(taskKeyFilter=...)`
- Note the `lastRunId`, workstation name, and error status (`ABEND`, `FAIL`).

### Step 2: Check Operator Instructions
Always retrieve operator instructions first; they often contain critical runbook steps or predefined remediation:
- Tool: `get_operator_instructions(taskId)`
- Check for required pre-conditions, known errors, or manual intervention procedures.

### Step 3: Fetch Task Execution Log
Examine the process output to locate stack traces, command errors, or exit codes:
- Tool: `get_task_log(runId=lastRunId, fromBottom=true, maxLines=250)`
- If log is voluminous, use `regex` (e.g. `(?i)error|exception|failed`) or start reading from the end.

### Step 4: Inspect JSON Context (if applicable)
For tasks utilizing dynamic variables, datasets, or JSONata expressions:
- Tool: `get_task_json_context(taskRunId=lastRunId)`
- Verify resolved input parameters, payload bindings, and variable evaluation.

### Step 5: Check Workstation / Agent Status
Verify whether the issue was environment- or agent-related:
- Tool: `get_workstation_in_plan_by_id(workstationId)`
- Check if the workstation is `ONLINE`, whether the agent is connected, or if a pool lacks members.

---

## 2. Stuck or Unstarted Task Diagnosis

When a task does not start as expected, inspect its status code:

| Status | Probable Cause | Diagnostic & Resolution Tool |
| :--- | :--- | :--- |
| **`HOLD`** | Task was placed on hold or waiting on predecessors. | Inspect dependencies. Release holds with `release_all_task_in_plan_dependencies_by_id` if approved. |
| **`FENCE`** | Task priority is below workstation fence threshold. | Check workstation fence via `get_workstation_in_plan_by_id`. Lower fence with `update_workstation_fence_by_id` or raise task priority with `change_task_in_plan_priority_by_id`. |
| **`READY`** (Not launching) | Workstation concurrency limit reached, or pool has no active members. | Check workstation `limit`. If limit is reached, increase with `update_workstation_limit_by_id`, or wait for concurrent tasks to finish. |
| **`WAIT`** | Waiting for required resource allocations or external conditions. | Query resource quantity via `query_resources_in_plan`. Update available quantity with `update_resource_quantity_by_id`. |
| **`INTRO` / `BOUND`** | Task is in transit or binding to an agent. | Verify agent connectivity in workstation details. |

---

## 3. Recovery Action Decision Matrix

Always confirm with the user before executing any mutating recovery action.

### Action Options:
1. **Rerun Task (`rerun_task_in_plan_by_run_id`)**
   - **When to use:** Transient failure resolved, input fixed, or step-level restart desired.
   - **Note:** Only the *last run* of a task can be rerun.
   - **Options:** Can override `workstation`, `priority`, `startTime`, or rerun a specific `stepName`.

2. **Cancel Task (`cancel_task_in_plan_by_id`)**
   - **`pending=true` (Default & Preferred):** Cancels the task while keeping downstream dependency chains intact (successors wait for other predecessors).
   - **`pending=false` (Immediate):** Hard cancellation; immediately aborts.

3. **Confirm Success or Abend (`confirm_task_in_plan_by_id`)**
   - **When to use:** Work was performed or corrected out-of-band, and UnO needs to mark the task completed (`SUCC`) or failed (`ABEND`) without re-execution.

4. **Adjust Priority (`change_task_in_plan_priority_by_id`)**
   - Scale: `0` (never runs) to `100` (highest).
   - Special Value: `101` bypasses resource dependencies and workstation limits.

5. **Release All Dependencies (`release_all_task_in_plan_dependencies_by_id`)**
   - **When to use:** Upstream predecessors cannot complete, but the downstream task must run anyway.

---

## 4. Endpoint & Event Source Health Triage

### Endpoints:
- **`actualStatus: ERROR`** with `AWSMSC048E The pool workstation has no member`:
  The assigned pool workstation contains no active agent instances. Check workstation pool membership or reassign the endpoint to an active workstation/cloud.
- **`actualStatus: ERROR`** with test connection error:
  Check endpoint credentials, target URL reachable status, SSL certificates, or proxy settings.
- **`actualStatus: AVAILABLE`** with `AWSMSC049E The connection is not being monitored`:
  Normal status for endpoints where `monitorFrequency` is not configured.
- **Toggling Status:**
  - Put endpoint online: `set_endpoint_online(endpointId)`
  - Put endpoint offline: `set_endpoint_offline(endpointId)`

### Event Sources:
- Check recent events received: `get_events_for_event_source(eventSourceId, from, to, triggering)`
- Enable/disable event processing: `set_event_source_online(eventSourceId)` / `set_event_source_offline(eventSourceId)`.
