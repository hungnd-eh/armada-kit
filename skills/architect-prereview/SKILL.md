---
name: architect-prereview
description: Pre-review an employment-hero PR against the architect checklist before asking the architect for review. Reads the PR diff and description, checks each item, and drafts the answers for the PR description. Use when asked to pre-review a PR, prepare a PR for architect review, or check a PR against the architect checklist.
---

# Architect Pre-Review

Read-only. Do not edit code. Do not post to GitHub. Do not run SQL or Redis commands. Output a report the PR author uses to fill the PR description.

## Steps

1. **Fetch.** Take the PR number from the input (a number or a URL in Thinkei/employment-hero). Run:
   - `gh pr view <n> --repo Thinkei/employment-hero --json title,body,files,headRefOid`
   - `gh pr diff <n> --repo Thinkei/employment-hero`

   If gh cannot read the PR, print the error and stop.
2. **Check each item** in the checklist below. Give each item one result:
   - PASS: the diff or the PR description shows the item is handled.
   - FAIL: the diff breaks the item. Give file:line from the diff.
   - N/A: the diff does not touch the area.
   - ASK AUTHOR: the PR description does not answer it, or the diff cannot show the answer.

   For each item, write a draft answer for the PR description. Write drafts in first person, in English, as the author would write them. Do not invent facts. If the answer is unknown, leave the draft as a question for the author.
3. **Architect review needed?** Apply the last section of the checklist. Check the repo's CODEOWNERS file for the architect team on any changed file. If one matches, architect review is needed.
4. **Print the report** in the format below.

## Report format

```
## Architect Pre-Review - PR <n>
Architect review needed: yes or no (reason)

### DB schema and migrations
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|

### Hot path and capacity
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|

### Failure behaviour
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|

### Security and authorization
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|

### Operability and release
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|

### Code structure
| # | Check | Result | Evidence | Draft answer |
|---|-------|--------|----------|--------------|
```

Use the group names above. Put the short item name in the Check column.

## Checklist

### DB schema and migrations

1. Each new column has a stated reason. Flag a column that an existing table or association already gives (for example a `*_uuid` column when the parent row has the same value). Flag a copied value unless it is a deliberate snapshot named `snapshot_*`.
2. A real relation has a foreign key, and the FK column is `bigint`, not `integer`. If there is no FK, the PR says why.
3. Names say what the column holds: `completed_rows`, not `done`. Use `source_organisation_id`, not `organisation_id`, when two organisations are involved.
4. One table per migration file.
5. No rename or drop of a column in use. The pattern is: add the new column, move the code to it, add the old column to `ignored_columns`, and drop it in a later release after the ignore is live in production. If data must move, use dual write and backfill.
6. No DB cop is disabled to add a column or table. The PR shows that existing tables cannot give the answer.

### Hot path and capacity

1. The PR states how many extra DB reads or external calls the change adds per request, message or mail. If the answer is not zero, the change caches it or the PR explains why not. `Query check:` lines are present in the PR description (the format is in the employment-hero repo's rules).
2. Redis: the PR gives an estimate of keys times bytes per key, including about 150 B overhead per key. It states the TTL and the cleanup path. No key per organisation or per user without this estimate. Prefer one bounded structure, for example a sorted set with the end time as the score. Shared Redis memory is often near its limit. A design that adds more than about 1% of a node needs an alternative or a discussion.
3. A query that may take seconds uses a short `SET LOCAL statement_timeout`. A Ruby timeout does not kill the query.
4. In batch loops and transactions: the batch size is capped (200 at most, also when it comes from an ENV var). Slow work (bcrypt, HTTP calls) is outside a transaction that holds `FOR UPDATE` locks. The PR does not rely on `statement_timeout` to bound memory or lock time.

### Failure behaviour

1. The PR states what happens when the new code raises or cannot decide: fail open (traffic continues) or fail closed (traffic is blocked). The PR description and the code comment both say which.
2. A guard, filter or interceptor on a shared path (Kafka publish, mail, push) rescues its own errors, reports them with the team's bug reporter, and does not block the message.
3. Metrics and logging inside a decision cannot change the decision. They are best effort. Errors and "could not resolve" cases are counted, so the size of the gap is visible.
4. A data-changing rake task or backfill:
   1. defaults to a dry run
   2. prints one count per matching rule. For a rule that can match real people, it also prints the counts that do not look like test data
   3. exits non-zero when any item failed
   4. keeps a checkpoint only with `expires_in`, or deletes it when the run finishes
   5. does not run a rule that can hit real users unless an explicit switch is set

### Security and authorization

1. Pundit is used with a permission key (see the permission-key convention in the employment-hero docs). A role check alone, such as an owner check, is not enough.
2. A feature that starts a session or an elevated state has a daily start limit (compare the existing impersonation throttle in the codebase) and a hard maximum lifetime that is not longer than the product needs.
3. The PR states whether privileged access or step-up is needed on start, and which was chosen.
4. No integer ids on external surfaces such as Kafka headers. See the guardrails rule for Ruby API surfaces in the employment-hero repo.

### Operability and release

1. Values that may need a quick change (TTLs, intervals, thresholds, batch sizes) come from ENV vars with a default, and they are validated (for example as a positive integer).
2. No `warn` or higher log on a high-volume path without a volume estimate. For a large volume, the PR notes that the platform team must be told before release.
3. Local feature-flag evaluation is used only for a short-lived release flag. The PR says so and removes the key after public release. A flag missing from the list evaluates to `false`. The flag name says what ON does, and the flag is created before release.
4. The PR states what to monitor after release (DB traffic, error counts, the new metric) and the ramp plan for caches: for example a TTL of 5 minutes, then 30 minutes, then 1 hour.

### Code structure

1. No new responsibility on `User` or another large model. Use a small class or a decorator.
2. No memoisation of a value that can change during the object lifetime (a membership, a flag). `reload` does not clear instance variables.
3. When two guards apply the same rule (for example one membership per organisation), the rule is written once and called from both.
4. No constant is declared twice. A new `CurrentAttributes` class is added to the reset list in the employment-hero repo.
5. The PR description matches the final code before review.

### When architect review is probably not needed

Architect review is probably not needed when none of these apply: a schema or `db/*schema.rb` change, a feature-flag initializer change, a new per-request or per-message read, a new Redis key pattern, a Kafka or mail publish path change, an auth or session change, or a data-changing task. Files owned by the architect team in CODEOWNERS still need their approval.

## Rules

- Label every claim VERIFIED (file:line or command output), INFERRED or HYPOTHESIS.
- Quote only what the diff or the PR description shows.
- Add new checklist items to this file only when the architect rule changes.
