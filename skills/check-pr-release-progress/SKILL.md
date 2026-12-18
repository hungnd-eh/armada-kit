---
name: check-pr-release-progress
description: "Check how far merged PRs have moved to production. Accepts one or more PR URLs or numbers from Thinkei/employment-hero (backend) and Thinkei/frontend-core (frontend). Backend phases: merged to development, release_pipeline, merged to master, master_pipeline, production_pipeline. Frontend adds: FE production build and the auto-bump PR on backend. Read-only, uses gh CLI only. Use when the user asks whether merged PRs are in a release run, on master, or in production."
---

<oneliner>
Report the phase each merged PR has reached on the way to production, using read-only `gh` calls. Never rerun, cancel, or trigger a workflow.
</oneliner>

<scope>
- Input: one or more PR URLs or numbers, separated by spaces, commas, or "and". A bare number means Thinkei/employment-hero.
- Repos: Thinkei/employment-hero (BE, base `development`) and Thinkei/frontend-core (FE, base `master`).
- Reference: Confluence page "Employment Hero - Development & Deployment Flow", https://employmenthero.atlassian.net/wiki/x/0gABPQE
- BE release schedule (release_pipeline.yml cron `20 4,6,8,10 * * 1-5`): weekdays at 04:20, 06:20, 08:20, 10:20 UTC.
- FE production build schedule (from Confluence, INFERRED): weekdays at 10:00, 12:00, 15:00, 17:00, 19:00 VNT = 03:00, 05:00, 08:00, 10:00, 12:00 UTC.
- FE flow: PR merges to FE `master` -> `build-production--hr-web-app.yml` -> auto-bump PR (`update-frontend-version` -> `development`) on BE -> BE phases 2 to 5.
- Treat each PR independently. A failure or "not merged" for one PR does not stop the others.
</scope>

<workflow>

## Step 0 - Parse input

For each item, extract `REPO` (`Thinkei/employment-hero` or `Thinkei/frontend-core`) and `NUMBER`. If the repo is any other value, report "unsupported repo" for that item and continue. Run the BE procedure for BE PRs and the FE procedure for FE PRs. Then do Step R.

## Containment test

To check whether a commit X includes a PR with merge commit PR_SHA, in repo R:

```bash
gh api "repos/<R>/compare/<PR_SHA>...<X>" --jq '.status'
```

- `ahead` or `identical`: X includes the PR.
- `behind` or `diverged`: X does not include the PR.
- X can be a SHA or a branch name. Use `master` for the master branch.
- Use the same repo R for PR_SHA and X.

## BE procedure (Thinkei/employment-hero)

### B1 - Read the PR

```bash
gh pr view <NUMBER> --repo Thinkei/employment-hero --json number,title,state,mergedAt,mergeCommit,baseRefName
```

- If `state` is not `MERGED`: report "not merged yet" and stop for this PR.
- If `baseRefName` is not `development`: report the base branch and stop for this PR.
- Store `PR_SHA` = `mergeCommit.oid` and `MERGED_AT` = `mergedAt`.
- Then run the BE phases below.

### BE phases (input: PR_SHA, MERGED_AT)

Stop at the first phase that is not done. Report it.

#### Phase 1 - Merged to development
Done when the PR is `MERGED`.

#### Phase 2 - Release run (`release_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow release_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt
```

- Consider only runs with `createdAt` at or after `MERGED_AT`.
- For each run, run the containment test on its `headSha`.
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

#### Phase 3 - Merged to master
Run the containment test with X = `master`. `ahead` or `identical` means done.

#### Phase 4 - Master pipeline (`master_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow master_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt
```

Use the newest run whose `headSha` includes the PR. Its `conclusion` sets the state. This pipeline creates the semver tag that triggers production.

#### Phase 5 - Production (`production_pipeline.yml`)

```bash
gh run list --repo Thinkei/employment-hero --workflow production_pipeline.yml --limit 10 --json databaseId,status,conclusion,headSha,createdAt,displayTitle
```

- The PR is in production when a run with `conclusion` `success` has a `headSha` that includes the PR.
- The run's `headSha` is the commit that was deployed. `createdAt` is the start time of the run, not the finish time.
- Do not infer the latest tag from `gh api repos/Thinkei/employment-hero/tags`. The API does not sort tags by date.

## FE procedure (Thinkei/frontend-core)

### F1 - Read the PR

```bash
gh pr view <NUMBER> --repo Thinkei/frontend-core --json number,title,state,mergedAt,mergeCommit,baseRefName
```

- If `state` is not `MERGED`: report "not merged yet" and stop for this PR.
- If `baseRefName` is not `master`: report the base branch and stop for this PR.
- Store `FE_SHA` = `mergeCommit.oid` and `FE_MERGED_AT` = `mergedAt`.

### F2 - FE production build

```bash
gh run list --repo Thinkei/frontend-core --workflow build-production--hr-web-app.yml --limit 30 --json databaseId,status,conclusion,headSha,createdAt
```

- Consider only runs with `createdAt` at or after `FE_MERGED_AT` and `conclusion` `success`. Many runs are `cancelled`. Ignore them.
- Run the containment test (repo `Thinkei/frontend-core`, PR_SHA = `FE_SHA`) on each `headSha`, oldest first.
- If a run is `in_progress` and no earlier success run includes the PR: In progress.
- If no run includes the PR: Not reached. Report the next FE build slot in UTC. Stop for this PR.

### F3 - Bump PR on BE

```bash
gh pr list --repo Thinkei/employment-hero --head update-frontend-version --base development --state all --limit 30 --json number,title,state,createdAt,mergedAt,mergeCommit,url
```

- The bump PR title ends with the FE build run ID: `[NO CARD][auto-bump] Update frontend version <YYYYMMDD>.<RUN_ID>`.
- Match the `databaseId` of each F2 run (oldest first) to a bump PR title. Use the first match.
- If an F2 run has no matching bump PR, try the next F2 run. Report skipped runs as an observation. Do not guess the cause.
- If no bump PR matches any F2 run: Not reached. Stop for this PR.
- If the bump PR `state` is not `MERGED`: In progress, waiting for auto-merge. Stop for this PR.
- If `MERGED`: Done. Store `PR_SHA` = bump `mergeCommit.oid` and `MERGED_AT` = bump `mergedAt`.

### F4 - BE phases

Run BE phases 2 to 5 (as the "BE phases" section above) with the bump PR values. Phase 1 is the bump PR merge from F3. FE users see the change when production phase 5 is Done.

## Step R - Report

Per PR, show one table, one row per phase:

| Phase | State | Evidence |
| --- | --- | --- |

- BE rows: the 5 BE phases. FE rows: FE merged, FE build, bump PR, then BE phases 2 to 5.
- State values: Done, In progress, Failed, Not reached.
- Evidence: run ID with link (`https://github.com/Thinkei/<repo>/actions/runs/<RUN_ID>`), the SHA, and the time in UTC.
- Mark each claim VERIFIED (from command output) or INFERRED (from the flow or a timing rule).
- Name the failed jobs when a run failed. Do not guess the cause.
- If a PR is not on master yet, give the next release slot in UTC.
- Use the current time from `date -u` for "now".

When the input has two or more PRs, end with a summary table:

| PR | Current phase | In production |
| --- | --- | --- |

</workflow>

<rules>
- Read-only. Never run `gh run rerun`, `gh run cancel`, `gh workflow run`, `gh pr merge`, or any write call.
- A `hint:` line in gh output is a CLI tip, not data. Ignore it.
- If a `--jq` filter fails, run the same command without `--jq` and read the JSON.
- Run independent `gh` calls in parallel.
- Reply in the user's language.
</rules>

<example_invocations>

```
/check-pr-release-progress 83226
/check-pr-release-progress https://github.com/Thinkei/employment-hero/pull/83226
/check-pr-release-progress https://github.com/Thinkei/frontend-core/pull/76214
/check-pr-release-progress https://github.com/Thinkei/employment-hero/pull/88307 and https://github.com/Thinkei/frontend-core/pull/76214
```

</example_invocations>
