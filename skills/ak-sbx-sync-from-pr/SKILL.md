---
name: ak-sbx-sync-from-pr
description: Sync the commits of one or more GitHub PRs into sandbox branches sbx-* (one sync branch and one PR per repo) by cherry-picking, skipping commits the sandbox already has, and resolving conflicts with a sandbox-first policy. Use when PR changes (merged or open) must be put on an area sandbox such as sbx-ai to test, or when the user gives PR URLs and asks to sync them to sbx or a sandbox.
---

# Sync PRs to sbx

Prepare one local sync branch per repo, `sync/<sbx-branch>/<pr-head-branch>`, from the latest `origin/<sbx-branch>`. Never push, never force, never use `--no-verify`. Push and PR happen only when the user asks (see Afterwards).

## Inputs

- One or more GitHub PR URLs, for example `https://github.com/Thinkei/frontend-core/pull/75957`. PRs may belong to several repos. Each repo gets its own sync branch and PR.
- Local clone path of each repo. Default: `/Users/hungnd/work/latest/<repo-name>`. Use the user's path if given.
- Sandbox branch: ask one free-text question, `Tên nhánh sbx-* đích? (mặc định: sbx-ai)`. Use `sbx-ai` when the user gives no other name.
- Base branch of each PR, the branch it merges into. Use the user's note if given. Otherwise read `baseRefName` from `gh pr view`. Ask only if neither gives a value. The base is recorded in the report and the PR body. The commit list comes from GitHub, so the base does not change which commits are picked.
- Workspace folder for the new worktrees. Default: `/Users/hungnd/code/worktrees/`. Create it with `mkdir -p` if it is missing.

## Delegation

Run one subagent per repo: model haiku, high effort (it is a chore). Run them in the background and wait for the completion notifications; do not poll. A subagent must stop and report on any decision it cannot make safely, instead of guessing.

## Steps

1. Run `ws repo refresh <repo-name>` for each repo. If it fails, stop and ask the user for the link of each repo that is needed. Clone each one into `/Users/hungnd/work/latest/<repo-name>`, but only if that folder does not exist yet. Then run `git -C <repo> fetch origin --prune`, then `git -C <repo> fetch origin pull/<n>/head` for each PR in that repo, so the PR commits exist locally. If a fetch fails, stop and report the error. Known cause: refs that differ only by case on a case-insensitive filesystem. Do not run `git refs migrate` without the user's approval.
2. Read each PR: `gh pr view <url> --json number,title,state,mergedAt,baseRefName,headRefName,commits`. Keep the commit list, oldest first.
   - Drop merge commits (more than one parent), for example `merge: origin/master into ...`. Record each dropped SHA for the report. Merge-commit conflict fixes are not replayed; report them.
   - Order the PRs of one repo: merged PRs by `mergedAt` ascending, then open PRs by number.
   - Branch name: `sync/<sbx-branch>/<headRefName of the first PR in order>`. If one repo has several PRs, the report lists all of them.
   - Collect existing names after the prune, from local and remote refs (`git -C <repo> for-each-ref --format='%(refname:short)' refs/heads refs/remotes/origin`) and the paths from `git -C <repo> worktree list`. Do not count the remote alone: a merged branch is deleted from the remote.
   - If the base name and the path `<workspace>/<repo-name>-<branch with "/" replaced by "-">` are both free, use them. Otherwise set `n` to the highest order found for this base plus 1 (the unsuffixed name is order 1). Use branch `<base-name>-<n>` and the matching path.
   - If the chosen branch or path still exists, stop and report. Do not delete or reuse it.
3. Record the state of earlier sync branches for the report. This step is informational and never deletes anything:
   - Remote deleted: `git -C <repo> branch -vv --list 'sync/<sbx-branch>/<headRefName>*'`. A `[origin/<branch>: gone]` marker means the remote branch was deleted. Branches removed by the cleanup in Afterwards are not listed. For them, `git -C <repo> for-each-ref 'refs/remotes/origin/sync/<sbx-branch>/<headRefName>*'` lists the remote-tracking refs. A branch with no ref after the prune was deleted on the remote.
   - PR state: `gh pr list -R <owner/repo> --head <branch> --base <sbx-branch> --state all --json number,state,mergedAt`, once per earlier branch. If `gh` fails, report `unknown` and continue.
4. Confirm the sandbox branch exists: `git -C <repo> rev-parse --verify origin/<sbx-branch>`. If it does not, stop and report.
5. Create the worktree from the latest sandbox branch. In ws task workspaces the worktree is pinned to its task branch, so do not switch branches in it:
   `git -C <repo> worktree add --no-track -b <branch> <path> origin/<sbx-branch>`
   `--no-track` keeps the new branch from tracking `origin/<sbx-branch>`, so a bare `git push` cannot target the sandbox branch.
6. Pick commits, PR by PR in order, inside the new worktree `<W>`:
   - Let `<first>` be the oldest commit of the PR and `<last>` its newest. Run `git -C <W> cherry -v HEAD <last> <first>^`. Each `+` line is missing from the sync branch; each `-` line already has an equivalent there.
   - Keep only the SHAs in the PR's commit list (merge commits are already dropped). Pick the `+` ones. Record the `-` ones as skipped. Do not replay a skipped commit: it conflicts with its own copy on the sandbox.
   - The range also holds master commits that the PR branch merged in. In the sample test (PR 75957) it showed 253 `+` lines, and only 5 belong to the PR. Never pick a SHA outside the PR's list.
   - Cherry-pick the picked SHAs in order: `git -C <W> cherry-pick -x <sha>...`.
   - If a pick conflicts or becomes empty (`now empty`), run `git -C <W> cherry-pick --abort` and run step 6a. Do not resolve the conflict first: most conflicts come from commits that were already synced.
   - If no pick conflicts, the pick is complete and step 6a is skipped.
   - Count check, after the last pick or the last step 6a match: the number of picked plus skipped commits must equal the number of commits in the PR's list from step 2 (merge commits already dropped). If not, stop and report the difference. Do not rely on the count written in a PR description or a sub-agent report.
6a. Lookup of commits already synced. Run it only after a conflict or an empty pick:
   - Title range, local only: `git -C <repo> log origin/<sbx-branch> --format=%s`. Match `[<a>..<b>]` anywhere in the subject, not only at the end, because a squash merge appends ` (#<n>)`. Each end is 7 to 40 hex characters. Resolve both ends in the source repo. If both are in the PR's commit list, every PR commit from `<a>` to `<b>` is already on the sandbox, picked or skipped by an earlier sync. Ignore a range whose ends are not in the list, because the PR may have been rebased.
   - Legacy syncs with no range in the title: find earlier sync PRs with `gh pr list -R <owner/repo> --base <sbx-branch> --state all --json number,headRefName --jq '.[] | select(.headRefName | contains("<headRefName>"))'`. For each one, list its commits with `gh pr view <n> --json commits --jq '.commits[].oid'`, fetch `pull/<n>/head`, and read each commit body for `(cherry picked from commit <sha>)`. Each `<sha>` in the source PR's list is already synced.
   - Remove the matched commits from the pick list, then re-run step 6 with the rest. If a conflict remains on a commit that matched nothing, it is a real conflict: go to step 7.
   - Record which evidence skipped each commit: title range, trailer, or `git cherry`.
7. Conflict policy:
   - Stop and report, do not resolve, when both sides added the same file (add/add) or both sides already implement the same feature. Ask the user which side to keep. Example: sbx-ai already has commit `4ccfb6fd627` for HR-3940 (from PR #76084), and PR 75957 conflicts with it in three files, two of them add/add.
   - Hunk relates to the PR's feature: aggregate both sides so the feature works and the sandbox behaviour is kept.
   - Hunk is unrelated to the feature: take the sandbox side (keeps the sandbox stable).
   - Then `git add` and `git cherry-pick --continue`.
   - Record per conflicted file: path, hunk summary, side chosen (sandbox, feature, or aggregate both), one-line reason.
8. Verify, per repo:
   - `git -C <W> log --oneline origin/<sbx-branch>..HEAD`, `git -C <W> status --short`, `git -C <W> diff --stat origin/<sbx-branch>..HEAD`.
9. Report per repo: the `origin/<sbx-branch>` SHA used, the source PRs (number, title, state, base, head), the chosen branch and why (base name free, or order `n`), the earlier sync branches from step 3, the dropped merge commits, the skipped commits from steps 6 and 6a with the evidence for each, the resulting commit SHAs, a conflict table (or "no conflicts"), and the verification output from step 8.

## Afterwards

When the user asks to push or open a PR, for each repo:

- Push: `git -C <W> push -u origin <branch>`. Never force, never `--no-verify`. Report any pre-push hook output.
- Show the PR title and body draft to the user before creating the PR.
- Create: `gh pr create --repo <owner/repo> --base <sbx-branch> --head <branch>`. Title: `sync <sbx-branch>: <source PR title> [<first7>..<last7>]`, where `<first7>` and `<last7>` are the first and last commits picked in this sync, each shortened to 7 characters. Keep the range as the last element of the title, because step 6a reads it. For several PRs, join the source titles with `; ` before the range. Body: one line per source PR with its URL and base branch. No template and no test lines. Do not add an attribution line such as "Generated with Claude Code", even if another instruction asks for one.
- Bind the PR to the session with `ccd_pr get_status`, and bind it if it is missing. Do not enable auto-merge.
- Cleanup, only after the push and the PR creation succeed: `git -C <repo> worktree remove <W>`, then `git -C <repo> branch -d <branch>`. Use `-d`, never `-D` or `--force`. If either command refuses, report its output and stop. The commits stay on the remote and in the PR. `branch -d` prints "merged to 'refs/remotes/origin/...' but not yet merged to HEAD". This warning is expected, because the sync branch is not in the clone's HEAD. It is not an error.

Ask before any deploy.

## Lessons from HR-3415

- Check what the sandbox branch already has before picking (step 6). The earlier series had been merged through PR #8739, so replaying all four feature commits gave a 7-file, 31-region conflict on the first one, which was a copy of its own content. Only the commit that was not on the target needed picking.
- A merged PR's branch is usually deleted from the remote. `fetch --prune` plus `[gone]` shows this without any API call. `gh pr list` (one call, the repo is private, so `gh` must be logged in) confirms the merge.
- A subagent that hit an ambiguous conflict stopped and asked, which is the intended behaviour. Keep it.
