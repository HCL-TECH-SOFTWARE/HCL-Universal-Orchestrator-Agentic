# UnO Run Watcher Key Filtering Patterns

This reference explains how to construct and use object keys when querying HCL Universal Orchestrator (UnO) via Run Watcher MCP tools.

## Key Principles

- **Human-Readable:** Keys are human-readable path strings that clearly identify the object hierarchy. Always prefer displaying keys to users rather than internal UUIDs.
- **Default to Broad Search:** Unless the user gives a specific fully-qualified path, always start with broad wildcard searches (`@/@#...`) and narrow down only if needed.
- **Wildcard Characters:**
  - `@`: Matches zero or more characters (e.g. `PAYROLL@` matches `PAYROLL`, `PAYROLL_DAILY`).
  - `?`: Matches exactly one character.
  - **Never** use `%` or `_` for key filters.

---

## Key Formats by Object Type

| Object Type | Key Structure | Example |
| :--- | :--- | :--- |
| **Task in Plan** | `/<wks_folder>/<wks_name>#/<folder>/<workflow>(<sched_time>).<task>` | `/CLOUD#/PAYROLL/DAILY(0600).PROCESS` |
| **Workflow in Plan** | `/<wks_folder>/<wks_name>#/<folder>/<workflow>(<sched_time>)` | `/CLOUD#/PAYROLL/DAILY(0600)` |
| **Workflow Definition** | `/<wks_folder>/<wks_name>#/<folder>/<workflow>` | `/CLOUD#/PAYROLL/DAILY` |
| **Workstation (Agent/Pool)** | `/<folder>/<workstation>` | `/CLOUD` or `/POOLS/DYNAMIC_AGENTS` |
| **Resource in Plan** | `/<wks_folder>/<wks_name>#/<resource>` | `/CLOUD#/DB_CONNECTIONS` |
| **Endpoint** | `/<folder>/<endpoint>` | `/REST` or `/SAP/PROD_GATEWAY` |
| **Event Source** | `/<folder>/<event_source>` | `/FILE_WATCHER` or `/KAFKA/TOPIC_INPUT` |

---

## Default Query Patterns

When no specific path is supplied, use these defaults:

- **Tasks in Plan (`taskKeyFilter`):** `/@/@#/@/@.@`
- **Workflows in Plan (`workflowKeyFilter`):** `/@/@#/@/@`
- **Workflow Definitions (`workflowKeyFilter`):** `/@/@#/@/@`
- **Workstations (`workstationKeyFilter`):** `/@/@`
- **Endpoints (`endpointKeyFilter`):** `/@/@`
- **Resources (`resourceKeyFilter`):** `/@/@#/@`
- **Event Sources (`eventSourceKeyFilter`):** `/@/@`

---

## Constructing Partial Key Filters

When a user supplies a partial name or path, construct the key filter carefully:

### 1. Workstation Prepending
If the user provides a path containing a workflow folder (starts with `/` or has folder segments) but no workstation prefix:
- User input: `/fld1/wkfl2`
  - Pattern: `@/@#/fld1/wkfl2` (prepend workstation wildcard only)
- User input: `fld1/wkfl2`
  - Pattern: `@/@#/fld1/wkfl2` (prepend workstation wildcard and leading slash)
- User input: `/server1#/fld1/wkfl2`
  - Pattern: `/server1#/fld1/wkfl2` (already includes workstation, keep intact)

### 2. Simple Name Search
If the user specifies only an object name without folders:
- User input: `PAYROLL_RUN` (workflow)
  - Pattern: `@/@#/@/@PAYROLL_RUN@`
- User input: `BACKUP` (task)
  - Pattern: `@/@#/@/@.@BACKUP@`

---

## Common Mistakes to Avoid

| User Input | Incorrect Pattern | Correct Pattern | Reason |
| :--- | :--- | :--- | :--- |
| `/fld1/wkfl2` | `@/@#/@/fld1/wkfl2` | `@/@#/fld1/wkfl2` | Do not insert an extra `/@` before the specified folder path. |
| `fld1/wkfl2` | `@/@#/@/fld1/wkfl2` | `@/@#/fld1/wkfl2` | The input is a path; only add workstation wildcard. |
| `DAILY*` | `@/@#/@/DAILY*` | `@/@#/@/DAILY@` | Run Watcher wildcards use `@`, not `*`. |
| `TASK_A` | `/TASK_A` | `@/@#/@/@.TASK_A` | Tasks must specify workflow workstation and workflow folder patterns. |
