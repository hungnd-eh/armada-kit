---
name: check-staging-deployment
description: "Monitor staging deployment status for an app using heroclistag. Polls every 2 minutes and notifies when the target commit is deployed or if it times out after 20 minutes. Use when you want to track whether a commit or PR has been deployed to staging."
---

<oneliner>
Poll `heroclistag app deployment-status <app>` every 2 minutes until the target commit is deployed to staging, or until 20 minutes have elapsed.
</oneliner>

<workflow>

## Prerequisites

- `heroclistag` on PATH, pointing at the staging environment. On the author's machine it is a shell alias. Other users need an equivalent command.
- `gh` authenticated with read access to the Thinkei org.
- Run inside `/loop` (see Step 3).

## Step 1 - Gather inputs

If the app name was not provided as an argument, ask:
- App name (e.g. `heroai`, `employment-hero`)
- Commit hash or PR URL

Accept either a full/short commit hash, or a GitHub PR URL like `https://github.com/Thinkei/heroai/pull/4520`.

## Step 2 - Resolve commit hash

### If a commit hash was provided
Use it directly. Store it as `TARGET_COMMIT`. A short hash (7+ chars) is fine for matching.

### If a PR URL was provided
Extract the repo and PR number from the URL. Use `gh` to check state and get the merge commit:

```bash
gh pr view <PR_NUMBER> --repo <ORG>/<REPO> --json state,mergeCommit,title
```

- If `state` is not `"MERGED"` yet, the PR is still open. Tell the user and poll every 2 minutes until it merges (same 20-minute total budget applies).
- Once merged, the merge commit hash is at `.mergeCommit.oid`. Use the first 7 characters as `TARGET_COMMIT` (or the full hash). Inform the user: "PR merged with commit `<hash>`. Now monitoring deployment..."

Note: GitHub sometimes shows the merge commit in PR comments as "Merged via the queue into staging with commit XXXXXXX" - but `gh pr view --json mergeCommit` is the reliable approach.

## Step 3 - Start polling loop

Run this skill inside `/loop` in dynamic mode (no interval), for example `/loop /check-staging-deployment heroai abc1234`. If it is not running inside `/loop`, `ScheduleWakeup` has no effect: tell the user and stop.

Record the start time. Poll every 2 minutes (120 seconds) with `ScheduleWakeup`, passing the same `/loop` input in its `prompt` parameter.

On each iteration:

### 3a - Run the command
```bash
heroclistag app deployment-status <APP>
```

Capture the full output.

### 3b - Check elapsed time
If more than 20 minutes have elapsed since the start, stop the loop and notify the user:

> "Deployment check timed out after 20 minutes. The staging deployment may be stuck. Check manually with: `heroclistag app deployment-status <APP>`"

Use `PushNotification` if available.

### 3c - Parse the output and determine status

Look for the "Deployment status:" line in the output. Extract the status (`Pending`, `Success`, `Failed`, etc.) and the commit hash on the line starting with `- commit:` (match the label case-insensitively).

**Deployment is successful** if any of the following is true:
- The "Deployment status:" section shows our `TARGET_COMMIT` (prefix match is fine) AND status is `Success`
- The "Deployment status:" section shows a commit that is NEWER than `TARGET_COMMIT` AND its status is `Success`. Newer means the shown commit contains `TARGET_COMMIT`. Check with `gh api repos/<ORG>/<REPO>/compare/<TARGET_COMMIT>...<shown_commit> --jq '.status'` and accept only `ahead`. The repo is the app's GitHub repo, for example `Thinkei/heroai`. A superseded commit that succeeded means our code is on staging.
- `TARGET_COMMIT` appears in the "Previous deployments:" section with `status: Success`

**Deployment is pending/in-progress** if:
- The "Deployment status:" shows `TARGET_COMMIT` with status `Pending` or similar non-terminal state

**Deployment failed** if:
- The "Deployment status:" shows `TARGET_COMMIT` with a failure status

**Commit not yet triggered** if:
- `TARGET_COMMIT` does not appear anywhere in the output yet (deployment hasn't been triggered)

### 3d - Act on status

- **Success**: Stop the loop. Notify the user with the deploy time and commit info. Show the full command output.
- **Failed**: Stop the loop. Notify the user that deployment failed. Show the full command output.
- **Not yet triggered or Pending**: Inform the user of the current status, schedule next check in 120 seconds.

## Output format

When reporting status each iteration, show:
- Elapsed time since start
- Current deployment status from the command
- Whether the target commit was found
- Time until next check (if continuing)

When done (success or timeout), use `PushNotification` to send a desktop notification summary.

## State across loop iterations

Pass these values forward via the `/loop` prompt so they survive across `ScheduleWakeup` wake-ups:
- App name
- Target commit hash
- Start timestamp (Unix epoch seconds via `date +%s`)

Include them in the `prompt` parameter of `ScheduleWakeup` so the next wake-up has full context to continue without asking the user again.

</workflow>

<example_invocations>

```
/check-staging-deployment heroai abc1234
/check-staging-deployment heroai https://github.com/Thinkei/heroai/pull/4520
/check-staging-deployment
```

</example_invocations>

<tips>
- The `heroclistag` command output uses short commit prefixes in the "Previous deployments" section (`- Commit: f27d809aa...`). Match using `startsWith` or grep prefix logic.
- For PR merge commit extraction: `gh pr view <N> --repo Thinkei/<repo> --json mergeCommit | jq -r '.mergeCommit.oid'`
- If the PR merge commit `.oid` is null, the PR isn't merged yet.
- Parse start time with `date +%s` (seconds since epoch) for easy elapsed time calculation.
- Keep the user informed on every poll iteration. Do not go silent.
</tips>
