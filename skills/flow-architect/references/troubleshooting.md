# Flow Architect Troubleshooting

Likely cause, how to verify, and the fix, for errors returned by Flow Architect tools.

| Symptom | Likely cause | Verify | Fix |
| :--- | :--- | :--- | :--- |
| `Invalid definition/newDefinition/changes: ... Unrecognized field` | Typo or a property that does not exist on this type or plugin | `get_definition_type_schema` (and `get_plugin_schema` for task plugins) | Correct the property name; do not retry the same payload |
| `The kind '...' does not match objectType '...'` | `kind` in the payload differs from `objectType` | Compare both | Align them; use `JobDefinition` / `JobStream`, not `Task` / `WorkFlow` |
| `Model property is not writable: id` (or `abstractId`, `modifiedBy`, `modifiedTime`) | Server-owned field sent in a patch | Inspect `changes` | Remove the field |
| `Model kind is not supported by this engine` / `No model API service is registered` | Kind hidden for the current engine, or not available | Check the `objectType` allowed values | Pick a supported kind; if it should exist, escalate |
| `Unsupported definition type` from `get_definition_type_schema` | Engine-specific name (e.g. `TaskTemplate`) or unknown type | Use the allowed values list | Use the V2 kind name, e.g. `JobDefinition` |
| `limit` rejected | Above the 1000 cap | Check the argument | Lower `limit` and page with `offset` |
| `objectIds must contain at least one identifier` / `At most 100 ...` | Empty, blank, or too many ids | Count the ids | Fix the list or split into batches |
| `patch_definition` returns `failed` entries | Per-object write error (conflict, validation, lock) | Read each `error`; `get_definition` that id | Fix the cause and retry only the failed ids; the others were already written |
| Schema or plugin schema not found | Plugin name or subtype wrong | `list_plugins` | Use the exact `pluginName` / `subtype` listed |
| `natural_language_to_jsonata` rejects `context` | Context is not a JSON object | Inspect the `get_task_json_context` result | Pass the object, not a string |
| `ERR: no expression was generated.` | The generator returned nothing | Retry with a clearer `userPrompt` and a context that contains the referenced fields | Refine the request; otherwise write the expression by hand |

## Escalation

Suspected data corruption, unexpected deletions, or writes that succeeded in part on many definitions: stop, report exactly what the tool results show, and escalate rather than attempting repairs. Never report a write as successful without the tool result.
