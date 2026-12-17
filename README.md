# armada-kit

Claude Code plugin with skills and tools for Armada and agentic workflows.

## Skills

| Skill | Purpose |
|-------|---------|
| `ak-sbx-sync-from-pr` | Sync commits of GitHub PRs into a sandbox branch (`sbx-*`) by cherry-picking, one sync branch and one PR per repo. |

## Install

In Claude Code:

```
/plugin marketplace add git@github.com:hungnd-eh/armada-kit.git
/plugin install armada-kit
```

Invoke a skill with its plugin prefix, for example `/armada-kit:ak-sbx-sync-from-pr`.

## Layout

```
.claude-plugin/     plugin manifest and marketplace entry
skills/<name>/      one folder per skill, with SKILL.md
```
