# Orchestration Query Language (OQL) Guide

Orchestration Query Language (OQL) is the filtering language used across UnO Run Watcher tools. It allows precise filtering using expressions structured like SQL `WHERE` clauses against object attributes.

---

## Generating OQL

Whenever an OQL query is complex or field paths are uncertain, use the `generate_oql_query` tool:

```json
{
  "description": "tasks in ABEND status that started today",
  "objectType": "TaskInPlan"
}
```

### Supported Object Types for `generate_oql_query`:
- `TaskInPlan`
- `TaskHistoryRun`
- `WorkflowInPlan`
- `WorkstationInPlan`
- `ResourceInPlan`
- `EndpointInPlan`
- `EventSourceInPlan`

> **Crucial Rule:** Preserve expressions returned by `generate_oql_query` exactly. Never replace `@` with `%` or strip `ORDER BY` clauses.

---

## OQL Syntax Rules

### 1. Structure
- Resembles a standard SQL `WHERE` clause.
- Operates on JSON attribute paths of the entity (e.g. `jobStreamName`, `status`, `config.baseURL`).
- Case-sensitive operators: `AND`, `OR`, `NOT`.

### 2. Operators

| Operator | Usage | Example |
| :--- | :--- | :--- |
| `=`, `!=` | Equality / Inequality | `status = 'ABEND'`, `type != 'robotiq'` |
| `<`, `<=`, `>`, `>=` | Relational comparisons | `priority > 50`, `limit <= 10` |
| `IN`, `NOT IN` | Inclusion in a list | `status IN ['ABEND', 'FAIL', 'STUCK']` |
| `LIKE`, `NOT LIKE` | Pattern matching | `jobName LIKE '@BACKUP@'` |
| `ILIKE` | Case-insensitive matching | `name ILIKE '@report@'` |

### 3. Literals & Quoting
- **Strings:** Must be enclosed in single quotes: `'SUCC'`, `'/CLOUD'`.
- **Lists:** Enclosed in square brackets: `['READY', 'EXEC']`.
- **Numbers & Booleans:** Unquoted: `100`, `true`, `false`.

### 4. Wildcards
- `@`: Matches zero or more characters.
- `?`: Matches exactly one character.
- ❌ **NEVER use SQL wildcards `%` or `_` in OQL filters.** Always use `@` and `?`.

### 5. Sorting
- Supports `ORDER BY <field> ASC` or `ORDER BY <field> DESC`.
- Example: `status = 'ABEND' ORDER BY startTime DESC`.

---

## Common OQL Patterns by Domain

### Tasks in Plan (`TaskInPlan`)
```sql
status IN ['ABEND', 'FAIL']
status = 'HOLD' AND priority = 0
workflowName LIKE '@PAYROLL@' AND status = 'EXEC'
```

### Task Execution History (`TaskHistoryRun`)
```sql
jobName = 'BACKUP' AND status = 'ABEND'
status = 'SUCC' AND jobStreamFolder = '/PROD'
startTime >= '2026-10-20T00:00:00Z' ORDER BY startTime DESC
```

### Workflows in Plan (`WorkflowInPlan`)
```sql
status = 'ABEND'
status = 'HOLD' ORDER BY priority DESC
name LIKE '@BILLING@' AND status = 'EXEC'
```

### Workstations (`WorkstationInPlan`)
```sql
type = 'POOL'
fence > 0
activeStates NOT IN ['ONLINE']
```

### Endpoints (`EndpointInPlan`)
```sql
status = 'ONLINE' AND actualStatus = 'ERROR'
type = 'restful'
folder = '/SARA/NOTIFY/'
```
