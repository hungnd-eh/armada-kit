# Deployment flow: from PR to production

Reference diagram for the `check-pr-release-progress` skill. Source: Confluence "Employment Hero - Development & Deployment Flow" and the `release_pipeline.yml` cron.

```
FE:  [FE master] --> [FE build] --> [Bump PR]
                                        |  auto-merges into development (BE)
                                        v
BE:  [BE development] ------------> [Release] --> [Master] --> [Production]
```

## Legend

- `FE master`: FE PR merged into `master` of `Thinkei/frontend-core`.
- `BE development`: BE PR merged into `development` of `Thinkei/employment-hero`.
- `FE build`: `build-production--hr-web-app.yml`, weekdays 10:00, 12:00, 15:00, 17:00, 19:00 VNT (03:00, 05:00, 08:00, 10:00, 12:00 UTC). Cancelled runs do not count.
- `Bump PR`: auto PR `update-frontend-version` into `development` of BE. The title ends with the FE build run ID. It auto-merges when CI passes.
- `Release`: `release_pipeline.yml`, weekdays 04:20, 06:20, 08:20, 10:20 UTC. Merges `development` into `master` when all tests pass.
- `Master`: `master_pipeline.yml`. Creates the semver tag.
- `Production`: `production_pipeline.yml`. Deploys to production.
- FE PRs and BE PRs share the last three steps. For an FE PR, the commit to check from `Release` onward is the merge commit of the bump PR.
