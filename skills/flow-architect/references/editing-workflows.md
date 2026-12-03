# UnO Flow Architect Editing Workflows

Step-by-step procedures. Every write step requires user confirmation first.

## Create
1. Schema: `get_definition_type_schema(objectType)`. For tasks: `list_plugins`, then `get_plugin_schema(pluginName, subtype?)`.
2. Check for an existing definition with the same key: `query_definitions(objectType, keyFilter=<key>)`.
3. Present the draft; on approval call `create_definition`.
4. Verify with `get_definition(objectType, id)` and report the key.

If the call fails with "Invalid definition: ... Unrecognized field", fix the property name against the schema; do not retry blindly.

## Patch (one or many)
1. Find targets: `query_definitions` (use `limit`/`offset` to page; never patch from an unbounded guess).
2. Read one with `get_definition` to confirm the property path and current value.
3. Build `changes` with only the properties to change.
4. Show the target keys and the change; on approval call `patch_definition(objectType, objectIds, changes)`.
5. Check `failed`; report failures with their ids and offer a retry for those ids only.

Patching arrays: the array is replaced whole, so send every element that should remain.

## Replace
1. `get_definition`, edit a copy, show the before/after difference.
2. On approval `replace_definition(objectType, objectId, newDefinition)`. Server-owned values are kept from the stored object.

## Delete
1. `get_definition` and show the key.
2. Ask for explicit approval naming the key; then `delete_definition`.
3. Report `deletedObjects` / `deletedCount`; dependent objects may be listed there.

## JSONata expression
1. `query_task_history_runs(oqlFilter="jobDefinitionAbstractId = '<id>'")`, pick a representative `jobRunId` (prefer a run that exercises the data the expression will see).
2. `get_task_json_context(taskRunId)`.
3. `natural_language_to_jsonata`: pick `expressionType` by the target field:
   - `NONE`: plain expression, any result type.
   - `BOOLEAN_EXPRESSION`: conditions such as `OUTPUTCOND`, `SUCCOUTPUTCOND`; must return true/false.
   - `EMBEDDED`: text/template content using `${...}` interpolation, optional `J:`, `Y:`, `T:` prefixes.
4. Pass `currentExpression` to improve an existing one. Show the result as a draft; apply via `patch_definition` only after confirmation.

## Hand-off to Run Watcher
Stop and use `run-watcher` when the request is about plan instances: status, logs, rerun, cancel, release dependencies, priority, workstation limits/fences, or submitting a service.
