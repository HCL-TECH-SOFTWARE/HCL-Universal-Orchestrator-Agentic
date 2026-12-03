# UnO Flow Architect MCP Tool Reference

Flow Architect tools act on **definitions**. Safety: Read-Only tools can run without confirmation; Mutating tools always need user confirmation.

## objectType

`objectType` names the model object kind (e.g. `Folder`, `Calendar`, `JobDefinition`, `JobStream`, `Endpoint`, `Workstation`, `VariableTable`, `Credentials`). The tool lists the allowed values for the current engine; hidden or unsupported kinds are rejected. Use the payload kind names: `JobDefinition` and `JobStream` (not the `Task` / `WorkFlow` aliases). `get_definition_type_schema` uses the same names.

## Definition Tools

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_definitions` | Read-Only | Search definitions; filters combine with AND. Default key filter `/@/@#/@/@`. Returns `results`, `total_count`, optional `warnings`. | `objectType`, `keyFilter`, `oqlFilter`, `limit` (max 1000), `offset` |
| `get_definition` | Read-Only | Returns the full model object (kind, key, def, status). | `objectType`, `objectId` |
| `create_definition` | **Mutating** | Creates a definition. Returns `id`, `key`. | `objectType`, `definition` (model object or bare def) |
| `replace_definition` | **Mutating** | Full replacement. `id`, modifier and modify time are kept from the stored object. Accepts `get_definition` output. | `objectType`, `objectId`, `newDefinition` |
| `patch_definition` | **Mutating** | Merges `changes` into one or more definitions. Returns `updated` (`id`, `key`), `updatedCount`, and `failed` (`id`, `error`) when any write failed. | `objectType`, `objectIds` (1–100), `changes` |
| `delete_definition` | **Mutating** | Deletes a definition. Returns `key`, `deletedObjects`, `deletedCount`. | `objectType`, `objectId` |

### Payload rules (create / replace / patch)
- Input is strictly parsed: unknown properties (typically typos) are rejected, including in nested objects.
- A model object `{"kind": ..., "def": {...}}` or a bare `def` is accepted. If `kind` is given it must match `objectType`.
- Server-owned fields (`id`, `abstractId`, `modifiedBy`, `modifiedTime`) cannot be set in a patch.
- Patch merge: nested objects merge recursively; arrays and scalars replace the existing value as a whole (to add one array item, send the full array).
- `objectIds` are trimmed and de-duplicated; ids are resolved and the patch validated for all of them before any write.

## Schema and Plugin Tools

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `get_definition_type_schema` | Read-Only | JSON Schema of a definition type. | `objectType`, `expandReferences` (default `true`) |
| `list_plugins` | Read-Only | Task type plugins with `pluginName`, `subtype`, localized name and description. | none |
| `get_plugin_schema` | Read-Only | JSON Schema of a plugin's task object, including the plugin-name key. Subtype is supported on UNO only; DIST takes `pluginName` alone. | `pluginName`, `subtype` (optional) |

## Conversion Tool

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `convert` | Read-Only | Converts definitions between the `SCHEDLANG`, `JSON` and `YAML` text formats. The text is only translated: nothing is read from or saved to the system. | `content`, `fromFormat`, `toFormat` (`SCHEDLANG`, `JSON` or `YAML`; must differ) |

- JSON and YAML definitions are model objects of the form `{"kind": "<objectType>", "def": {...}}`, the same shape as `get_definition` output.
- Unknown properties and invalid syntax are rejected with the parser's message.

## JSONata and Run Context Tools

| Tool | Type | Description | Key Parameters |
| :--- | :--- | :--- | :--- |
| `query_task_history_runs` | Read-Only (shared with Run Watcher) | OQL query over task history runs; `jobRunId` feeds the next tool. | `oqlFilter`, `limit`, `offset`, `includeContext` |
| `get_task_json_context` | Read-Only (shared with Run Watcher) | Runtime JSON context of one run. | `taskRunId` |
| `natural_language_to_jsonata` | Read-Only (UNO only) | Generates a JSONata expression from a request and a run context. | `context` (JSON object), `userPrompt`, `expressionType` (`NONE` default, `BOOLEAN_EXPRESSION`, `EMBEDDED`), `currentExpression` (optional) |

`natural_language_to_jsonata` returns `ERR: no expression was generated.` when nothing is produced; a `context` that is not a JSON object is rejected.
