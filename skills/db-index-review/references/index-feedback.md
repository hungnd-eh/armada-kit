# Index feedback reference

Sources:
- Review feedback on an employment-hero backend PR (reviewer name and IDs removed).
- Confluence: "Best Practices for Index Creation and Deletion" (internal page).

## Code checks

| # | Check | Why |
|---|-------|-----|
| C1 | `disable_ddl_transaction!` is present. | `CREATE INDEX CONCURRENTLY` cannot run in a transaction. |
| C2 | `algorithm: :concurrently` on `add_index` and `remove_index`. | Avoids a write lock on a large table. |
| C3 | If `if_not_exists: true` is used, the PR or the author notes that an INVALID index with the same name makes the retry skip silently. A green migration does not prove a valid index. | See incident below. |
| C4 | `down` mirrors `up` (`remove_index` with `algorithm: :concurrently`, `if_exists: true`). | Safe rollback. |
| C5 | Partial index `where:` matches the scope or query predicate exactly. | Postgres uses a partial index only if the predicate matches. |
| C6 | Column order matches the query filter and the `ORDER BY` (for example `(organisation_id, id)` for `id DESC` lists). | Column order decides if the index is usable. |
| C7 | Unique index: the migration records a duplicate check (query and result). | A unique build fails if data has duplicates. |
| C8 | Index has an explicit short `name:` under the 63 character Postgres limit. | Avoids silent truncation. |

## Replacing an index

Use two deployments:
1. Deployment 1: create the new index. Confirm it is valid. Confirm Postgres uses it.
2. Deployment 2: drop the old index.

If one PR creates the new index and drops the old one, mark FAIL. Reason: if the build fails, the table has no suitable index.

## After deploy

Run on PROD for every region (AU, and the others the app deploys to). The statement timeout can fail the build in one region only.

Validity (replace `<index_name>`):

```sql
SELECT c.relname AS index_name, i.indisvalid, pg_size_pretty(pg_relation_size(i.indexrelid)) AS index_size
FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
WHERE c.relname = '<index_name>';
```

The table below is INFERRED and not yet checked against Postgres documentation. Confirm the `index_size` split before you rely on it.

| index_size | indisvalid | Meaning | Action |
|---|---|---|---|
| Zero | false | Build failed. | `DROP INDEX CONCURRENTLY <index_name>;` then rebuild. |
| Not zero | false | Build ended, Postgres marked it failed. The planner ignores it. | `REINDEX INDEX CONCURRENTLY <index_name>;` or drop and rebuild. |
| Not zero | true | Index is usable. | None. |

Monitor a running build: `SELECT * FROM pg_stat_progress_create_index;`

If the build timed out, search the DB logs for `canceling statement due to statement timeout` with the index name.

Plan check: run `EXPLAIN (ANALYZE, BUFFERS)` on the main query. Confirm the plan uses the new index. Note: `ANALYZE` runs the query.

## Incident (anonymised)

- A concurrent index was created with `if_not_exists: true` on a large audit table.
- One region's migration failed. The retry passed.
- Risk: a failed concurrent build leaves an INVALID index. The retry skips it, so the migration is green while queries ignore the index and scan the table.
- Request from the review: check `indisvalid` on PROD. If false, drop and rebuild. Also test the changed behaviour manually before merge.
