# armada-kit

Claude Code plugin with skills and tools for Armada and agentic workflows.

## Skills

| Skill | Purpose |
|-------|---------|
| `sbx-sync-from-pr` | Sync commits of GitHub PRs into a sandbox branch (`sbx-*`) by cherry-picking, one sync branch and one PR per repo. |
| `check-pr-release-progress` | Show how far a merged employment-hero PR has moved through the release pipeline. |
| `check-staging-deployment` | Poll staging deployment status for an app until a commit is deployed or 20 minutes pass. |
| `db-index-review` | Review a PR that adds, changes or removes a Postgres index. |
| `migration-log-lookup` | Trace what happened to a Rails migration on staging or production, using Datadog logs. |
| `architect-prereview` | Pre-review an employment-hero PR against the architect checklist and draft the PR description answers. |

## Install

In Claude Code:

```
/plugin marketplace add git@github.com:hungnd-eh/armada-kit.git
/plugin install ak
```

Invoke a skill with its plugin prefix, for example `/ak:sbx-sync-from-pr`.

## Prerequisites

- `gh` CLI, logged in with access to the Thinkei org (`check-pr-release-progress`, `check-staging-deployment`, `db-index-review`, `sbx-sync-from-pr`, `architect-prereview`).
- Datadog MCP server (`migration-log-lookup`).
- `heroclistag` on PATH (`check-staging-deployment`).
- Claude Code `/loop` (`check-staging-deployment`).

## Layout

```
.claude-plugin/     plugin manifest and marketplace entry
skills/<name>/      one folder per skill, with SKILL.md
```
