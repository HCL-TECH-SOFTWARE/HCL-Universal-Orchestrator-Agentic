---
name: flow-architect
description: Design and edit HCL Universal Orchestrator (UnO) definitions using Flow Architect MCP tools — the design-time counterpart of Run Watcher. Use when querying, creating, replacing, patching, or deleting definitions (folders, calendars, job definitions, job streams, endpoints, workstations, variable tables, credentials, ...), looking up definition or task-type plugin JSON schemas, listing plugins, or generating JSONata expressions from a task run's JSON context. For monitoring, diagnosing, or recovering workloads that are already in the plan (reruns, cancels, logs, priorities), use run-watcher instead.
license: Apache-2.0
---

# UnO Flow Architect Tools Skill

This skill guides the use of Flow Architect tools to **design and maintain definitions** in HCL Universal Orchestrator (UnO).

---

## Flow Architect vs Run Watcher: Who Does What

| | **Flow Architect** (this skill) | **Run Watcher** ([run-watcher](../run-watcher/SKILL.md)) |
| :--- | :--- | :--- |
| Role | Design specialist: author and edit definitions | Observability specialist: monitor, diagnose, recover |
| Works on | **Definitions** (the model: what is stored and will run) | **The plan** (what is running or has run: tasks/workflows in plan, workstations, resources, endpoints, event sources) |
| Typical asks | "Create a calendar", "change the description of these job definitions", "what fields does an endpoint have?", "write a JSONata condition" | "Why did this job ABEND?", "rerun it", "release its dependencies", "raise the agent limit" |
| Tools | `query_definitions`, `get_definition`, `create_definition`, `replace_definition`, `patch_definition`, `delete_definition`, `get_definition_type_schema`, `get_plugin_schema`, `list_plugins`, `convert`, `natural_language_to_jsonata` | `query_*_in_plan`, `get_*_in_plan_by_id`, `get_task_log`, `rerun_*`, `cancel_*`, `submit_*`, `generate_oql_query`, ... |
| Shared tools | `query_task_history_runs`, `get_task_json_context` (both agents can call them) | |

**Boundary rules**
- Changing a definition does **not** change work already in the plan. To act on plan instances (cancel, rerun, reprioritise), hand over to Run Watcher.
- Run Watcher diagnoses a failure; Flow Architect fixes the definition that caused it. A typical hand-off: Run Watcher finds the failing expression or parameter in a run's log/context, then Flow Architect patches the job definition.
- Do not use `query_definitions` to look for run status, and do not use Run Watcher tools to edit definitions.

---

## Core Operational Mandates

1. **Inspect Before Changing:** Call `get_definition` (or `query_definitions`) before `replace_definition`, `patch_definition`, or `delete_definition`, and show the user what will change.
2. **Confirm Mutating Actions:** `create_definition`, `replace_definition`, `patch_definition`, and `delete_definition` all write. Explain the impact and get user confirmation first. `delete_definition` always needs explicit approval and a stated key.
3. **Check the Schema, Don't Guess Fields:** Call `get_definition_type_schema` (and `get_plugin_schema` for task type plugins) before composing a payload. Unknown properties are **rejected**, not ignored.
4. **Keys Over IDs:** Show users keys (e.g. `/PAYROLL/DAILY`); use `objectId` only where tools require it, taken from `query_definitions` results.
5. **Prefer the Smallest Write:** Use `patch_definition` for property changes, `replace_definition` only for a full rewrite.
6. **No Secrets in Payloads or Replies:** Never invent or echo passwords, tokens, or other credentials; use placeholders and ask the user to supply real values through their own channel.
7. **Report Faithfully:** State exactly which definitions were created, changed, or failed; never claim a write succeeded without the tool result.
8. **Clear Formatting:** Summarize the situation in 1–2 sentences, use Markdown tables for lists of definitions or before/after comparisons, and end with a clear next step.

---

## Detailed References

- **Tool Inventory:** [references/tool-reference.md](references/tool-reference.md) — parameters, payload shapes, and return values for every Flow Architect tool.
- **Editing Workflows:** [references/editing-workflows.md](references/editing-workflows.md) — create, patch (single and bulk), replace, delete, and JSONata procedures.

- **Key Filters and OQL:** [references/keys-and-oql.md](references/keys-and-oql.md) — wildcard and OQL rules (shared with Run Watcher, see its [key-patterns](../run-watcher/references/key-patterns.md) and [oql-guide](../run-watcher/references/oql-guide.md)), what differs for definitions, and paging.
- **Troubleshooting:** [references/troubleshooting.md](references/troubleshooting.md) — cause, verification, and fix for common Flow Architect tool errors.

---

## Quick Tool Matrix

| Scenario / Intent | Recommended Tool(s) | Mode |
| :--- | :--- | :--- |
| Find definitions by key or OQL | `query_definitions` (`objectType`, `keyFilter`, `oqlFilter`, `limit`, `offset`) | Read-Only |
| Inspect one definition | `get_definition` | Read-Only |
| Learn the fields of a definition type | `get_definition_type_schema` | Read-Only |
| Discover task type plugins | `list_plugins` | Read-Only |
| Learn a plugin's task configuration | `get_plugin_schema` (`pluginName`, optional `subtype`) | Read-Only |
| Find a run to build an expression from | `query_task_history_runs`, then `get_task_json_context` | Read-Only |
| Convert definitions between SchedLang, JSON and YAML | `convert` (`content`, `fromFormat`, `toFormat`) | Read-Only |
| Write a JSONata expression | `natural_language_to_jsonata` | Read-Only |
| Add a definition | `create_definition` | **Mutating** |
| Change some properties (one or many definitions) | `patch_definition` (`objectIds` list, `changes`) | **Mutating** |
| Rewrite a whole definition | `replace_definition` | **Mutating** |
| Remove a definition | `delete_definition` | **Mutating** |

---

## Core Workflows

### 1. Create a Definition
1. `get_definition_type_schema(objectType)`; for a task, also `list_plugins` then `get_plugin_schema`.
2. Draft the model object `{"kind": "<objectType>", "def": {...}}` (a bare `def` is also accepted) and show it to the user.
3. After confirmation, `create_definition`; report the returned `id` and `key`.

### 2. Change Definitions
1. `query_definitions` to locate them; `get_definition` to read the current state.
2. Propose the change as a minimal `changes` object (nested objects merge; arrays and scalars are replaced whole).
3. After confirmation, `patch_definition(objectType, objectIds=[...], changes)`. Up to 100 ids; the same change is applied to each.
4. Read the result: `updated` lists successes, `failed` lists per-id errors. Writes are not transactional, so report partial failures and offer to retry the failed ids.

### 3. Generate a JSONata Expression
1. Locate a representative run: `query_task_history_runs` (OQL on `jobDefinitionAbstractId` or `jobInPlanId`).
2. `get_task_json_context(taskRunId=jobRunId)`.
3. `natural_language_to_jsonata(context, userPrompt, expressionType, currentExpression?)`; choose `expressionType` by target field (`NONE`, `BOOLEAN_EXPRESSION`, `EMBEDDED`).
4. Treat the output as a draft: show it, then place it in the definition with `patch_definition` after confirmation.
