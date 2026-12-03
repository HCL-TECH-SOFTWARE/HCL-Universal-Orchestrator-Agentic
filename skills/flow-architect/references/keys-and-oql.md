# Flow Architect Key Filters and OQL

`query_definitions` takes a `keyFilter` and an `oqlFilter`, combined with AND. Wildcard and OQL syntax are the same as in Run Watcher ([key-patterns](../../run-watcher/references/key-patterns.md), [oql-guide](../../run-watcher/references/oql-guide.md)); this page lists what changes for definitions.

## Key filters

- Wildcards: `@` (zero or more characters) and `?` (exactly one). Never `%`, `_` or `*`.
- Default when `keyFilter` is omitted: `/@/@#/@/@`. For kinds that are not tied to a workstation, give a plain path instead, e.g. `/<folder_path>/<name>`.
- Definition keys carry **no scheduled time** (no `(0600)` suffix): that suffix belongs to plan instances and is Run Watcher territory.
- The filter is parsed per kind with the engine's filter grammar; a `;` is rejected, and a syntax error returns an invalid-filter error. Copy the key format from a real result of `query_definitions` for that kind rather than composing it from memory.
- Partial input, same rules as Run Watcher: a path with folder segments but no workstation gets only the workstation wildcard prepended (`/fld1/wkfl2` → `@/@#/fld1/wkfl2` for a workstation-qualified kind); a bare name is wrapped in `@` wildcards. Do not insert an extra `/@` before the given folder path.
- Non-matching warnings come back in `warnings`; report them instead of ignoring them.

## OQL (`oqlFilter`)

- Same operators and quoting as Run Watcher: `=`, `!=`, `<`, `<=`, `>`, `>=`, `IN [...]`, `LIKE`/`ILIKE` with `@`/`?`, strings in single quotes, `ORDER BY <field> ASC|DESC`. Operators `AND`, `OR`, `NOT` are upper case.
- Fields are properties of the **definition** (see `get_definition_type_schema`), e.g. `name = 'MyFolder'` or `description LIKE '@test@'`. Plan fields such as `status`, `actualStatus` or `startTime` do not exist on definitions.
- `generate_oql_query` is a Run Watcher tool and is not available to Flow Architect, and its object types are plan types. Build definition OQL from the schema field names. `query_task_history_runs` takes OQL over run-history fields (`jobName`, `jobStreamName`, `status`, `jobRunId`, `jobDefinitionAbstractId`, ...), not definition fields.
- Never use OQL to guess a field: if the schema does not list it, ask the user or inspect a `get_definition` result.

## Paging

- `limit` defaults to the tool default and is capped at 1000; larger values are rejected. Page with `offset`, and use `total_count` (present when above 0) to know how many pages remain.
- Before a bulk `patch_definition`, page through the full candidate set and show the user the count and a sample of keys.
