---
name: migration-log-lookup
description: Trace what happened to a Rails migration on staging or production using Datadog logs. Use when asked "did migration X run", "why is an index or constraint invalid", "find the deploy/migrate log", or when a migration may have hit statement_timeout. Employment Hero monolith (service employment-hero).
---

# Migration log lookup (Datadog)

## Why this exists

The search tool defaults to `storage_tier: indexes` (VERIFIED: tool schema). Migration job output may not be in the indexed logs (INFERRED from the author's observation, not re-checked). A search without the flex tier can return 0 rows that look like "no logs". Query the flex tier first.

## Steps

1. Get the migration version and class name (file name `db/migrate*/<version>_<snake_name>.rb`) and the merge time of the PR (`gh pr view <n> --json mergedAt`).
2. Find the log search operation with `search_datadog_sdk`, then run the query through `execute_code`. Use `search_datadog_logs` only if `execute_code` still fails after following its error guidance. Log search is read-only. Do not use write tools.
3. Search with the flex tier. Use a window of at least the merge day (deploy can run hours after merge).
   - Flex tier: `storage_tier: "flex"` on the `search_datadog_logs` schema (VERIFIED). Confirm the equivalent parameter for `execute_code` with `search_datadog_sdk`.
   - Query, all migrations of the deploy: `env:production service:"employment-hero" "Migrating"`
   - Query, one migration and errors: `env:production service:"employment-hero" ("<ClassName>" OR "<version>" OR "statement timeout")`
   - Use `env:staging` for staging. Sandboxes (`sbx-*`) may use other env tags: run a discovery query with `"Migrating"` and no env filter.
   - Sort `timestamp` ascending to read the story in order.
4. Read the sequence per host:
   - `Migrating to <Class> (<version>)` and `== <version> <Class>: migrating` = start.
   - `== <version> <Class>: migrated (N.NNNNs)` = finish.
   - Error lines (`PG::QueryCanceled`, `ActiveRecord::QueryCanceled`) usually carry no migration name. Attribute them by time order on the same host (start, error, restart). Label this INFERRED. Ask the user to open the error line for the stack trace if direct proof is needed.
5. If the result includes a Logs Explorer URL (the field name is not verified), give it to the user so they can verify. Do not build the URL by hand.

## Interpretation notes

- Elapsed time from `migrating` to the error line approximates the effective `statement_timeout` of the migration job. It can differ from the console value (console showed `1min` while the job cancelled at about 120s).
- `CREATE INDEX CONCURRENTLY` cancelled or failed leaves an INVALID index. A rerun with `if_not_exists: true` sees the index and skips it, then reports `migrated` in seconds. A very short second run after an error is the signature of this trap.
- Confirm in a Rails console on the target env (read-only):
  - `SELECT c.relname, i.indisvalid FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid WHERE i.indrelid = '<table>'::regclass AND c.relname = '<index>'`
  - `SELECT version FROM schema_migrations WHERE version = '<version>'`
  - `SHOW statement_timeout`
- Invalid indexes are ignored by the planner (Seq Scan) but still updated on every write.

## Rules

- Label every claim VERIFIED, INFERRED or HYPOTHESIS. A 0-row result without the flex tier proves nothing.
- Read-only. Do not run anything against PROD from here. Give the user console commands to run.
- Never include personal data in the query text.
