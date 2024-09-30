This page collects information on what alerts affecting the [C8 monorepo CI](https://github.com/camunda/camunda/actions) mean and how to respond to them. For general information on the CI see the [CI & Automation page](https://github.com/camunda/camunda/wiki/CI-&-Automation).

## Merge Queue High Failure Rate

Unsuccessful GHA jobs in the [merge queue](https://github.com/camunda/camunda/wiki/CI-&-Automation#github-merge-queue) [to "main"](https://github.com/camunda/camunda/queue/main) mean that PRs cannot get merged. Those same jobs being green is a precondition for enqueuing a PR for the merge queue thus a high failure rate over the last hours can indicate a general CI instability e.g. with infrastructure.

This can potentially block all developers in the monorepo and needs to be investigated quickly.

### Troubleshooting

Verify the high rate of unsuccessful GHA jobs over the last hours in the [CI Health dashboard](https://dashboard.int.camunda.com/d/bdmo5l8puugaoc/ci-health-camunda-camunda-monorepo). Drill down into the list of recent unsuccessful jobs and check their GHA logs for common symptoms and correlate [known issues](https://github.com/camunda/camunda/wiki/CI-&-Automation#issue-tracking).

### Solutions

Depends on the kind of failure. In general, quick mitigations/workarounds are preferred to unblock developers before going into root cause detection.