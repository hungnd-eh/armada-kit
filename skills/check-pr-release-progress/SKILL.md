---
name: check-pr-release-progress
description: "Check how far a merged employment-hero (backend) PR has moved through the release pipeline: merged to development, release_pipeline run, merged to master, master_pipeline, production_pipeline. Read-only, uses gh CLI only. Use when the user asks whether a merged PR is in a release run, on master, or in production."
---

<oneliner>
Report the phase a merged PR has reached in Thinkei/employment-hero, using read-only `gh` calls. Never rerun, cancel, or trigger a workflow.
</oneliner>

<scope>
- Covers Thinkei/employment-hero (backend) only. Frontend PRs (Thinkei/frontend-core) merge to master and follow a different flow. Say so and stop.
- Reference: Confluence page "Employment Hero - Development & Deployment Flow", https://employmenthero.atlassian.net/wiki/x/0gABPQE
- Release schedule (from release_pipeline.yml cron `20 4,6,8,10 * * 1-5`): weekdays at 04:20, 06:20, 08:20, 10:20 UTC.
</scope>

<workflow>

## Step 1 - Read the PR

Input: PR number or URL. Extract the number.

```bash
gh pr view <PR_NUMBER> --repo Thinkei/employment-hero --json number,title,state,mergedAt,mergeCommit,baseRefName
```

- If `state` is not `MERGED`: report "not merged yet" and stop.
- If `baseRefName` is not `development`: report the base branch and stop. This flow does not apply.
- Store `PR_SHA` = `mergeCommit.oid` and `MERGED_AT` = `mergedAt`.

## Step 2 - Containment test

To check whether a commit X includes the PR, compare PR_SHA with X:

```bash
gh api "repos/Thinkei/employment-hero/compare/<PR_SHA>...<X>" --jq '.status'
```

- `ahead` or `identical`: X includes the PR.
- `behind` or `diverged`: X does not include the PR.
- X can be a SHA or a branch name. Use `master` to check the master branch.

## Step 3 - Walk the phases in order

Stop at the first phase that is not done. Report it.

### Phase 1 - Merged to development
Done when Step 1 returns `MERGED`.

### Phase 2 - Release run (`release_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow release_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt
```

- Consider only runs with `createdAt` at or after `MERGED_AT`.
- For each run, run the containment test (Step 2) on its `headSha`.
- Use the newest run that includes the PR. Its `status` and `conclusion` set the phase state:
  - `status` is not `completed`: In progress.
  - `conclusion` is `success`: Done. The run merges development into master in job `merge_branch` (VERIFIED in `release_pipeline.yml`, lines 85-99).
  - `conclusion` is `failure`: Failed.
  - `conclusion` is `cancelled`: Not finished. Check whether a newer run includes the PR.
- If none includes the PR yet: Not reached. Report the next scheduled slot in UTC.

For an in-progress or failed run, list its jobs:

```bash
gh run view <RUN_ID> --repo Thinkei/employment-hero --json status,conclusion,jobs --jq '{status, conclusion, failed: [.jobs[] | select(.conclusion == "failure") | .name], running: [.jobs[] | select(.status != "completed") | .name]}'
```

Do not read the logs unless the user asks. If they ask, use `gh run view <RUN_ID> --log-failed | tail -100`.

### Phase 3 - Merged to master
Run the containment test with X = `master`. `ahead` or `identical` means done.

### Phase 4 - Master pipeline (`master_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow master_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt
```

Use the newest run whose `headSha` includes the PR (Step 2). Its `conclusion` sets the state. This pipeline creates the semver tag that triggers production.

### Phase 5 - Production (`production_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow production_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt,displayTitle
```

- The PR is in production when a run with `conclusion` `success` has a `headSha` that includes the PR (Step 2).
- The run's `headSha` is the commit that was deployed.
- Do not infer the latest tag from `gh api repos/Thinkei/employment-hero/tags`. The API does not sort tags by date.

## Step 4 - Report

Show one table, one row per phase:

| Phase | State | Evidence |
| --- | --- | --- |

- State values: Done, In progress, Failed, Not reached.
- Evidence: run ID with link `https://github.com/Thinkei/employment-hero/actions/runs/<RUN_ID>`, the SHA, and the time in UTC.
- Mark each claim VERIFIED (from command output) or INFERRED (from the flow or a timing rule).
- Name the failed jobs when a run failed. Do not guess the cause.
- If the PR is not on master yet, give the next release slot in UTC.
- Use the current time from `date -u` for "now".

</workflow>

<rules>
- Read-only. Never run `gh run rerun`, `gh run cancel`, `gh workflow run`, `gh pr merge`, or any write call.
- A `hint:` line in gh output is a CLI tip, not data. Ignore it.
- If a `--jq` filter fails, run the same command without `--jq` and read the JSON.
- Reply in the user's language.
</rules>

<example_invocations>

```
/check-pr-release-progress 83226
/check-pr-release-progress https://github.com/Thinkei/employment-hero/pull/83226
```

</example_invocations>
