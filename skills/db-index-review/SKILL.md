---
name: db-index-review
description: Review a PR that adds, changes or removes a Postgres index (Rails migration with add_index, remove_index, CREATE INDEX). Produces a checklist of what to verify in code, after deploy on PROD, and before merge. Use when asked to review a PR with DB migrations or indexes, or when the diff contains db/migrate files that touch indexes.
---

# DB Index Review

Read-only review. Do not edit code. Output a checklist the author can follow.

## Steps

1. **Detect.** List PR files (`gh pr view <n> --json files`). Select `db/migrate/*` files that contain `add_index`, `remove_index`, `create_index` or raw `CREATE INDEX`. If none, say so and stop.
2. **Read each migration.** Use the PR head, not `development`: run `git fetch origin pull/<n>/head`, then `git show FETCH_HEAD:<path>` for each migration file.
3. **Run the code checks** in `references/index-feedback.md` section "Code checks". Mark each PASS / FAIL / N/A with file:line.
4. **Run the replacement check** if the PR drops or replaces an index (section "Replacing an index").
5. **List the post-deploy actions** (section "After deploy"). Fill the real index name and table into the SQL.
6. **Print the report** in this format:

```
## DB Index Review - PR <n>
| # | Migration | Check | Result | Evidence |
|---|-----------|-------|--------|----------|

### After deploy (author must run on PROD)
1. <SQL with real index name>
2. <expected result and the action if it differs>

### Before merge
- Manually test the changed behaviour.
```

## Rules

- Label every claim VERIFIED (file:line or command output), INFERRED or HYPOTHESIS.
- Do not run SQL against PROD. Give the command for the author to run.
- Add new reviewer feedback to `references/index-feedback.md`, not to this file.
