> [!WARNING]
> **This page has been migrated to the monorepo documentation site.**
> The canonical version is now maintained at **https://camunda.github.io/camunda/infrastructure-services/**.
> Please do not edit this wiki page — contributions and updates should be made to [`docs/monorepo-docs/infrastructure-services.md`](https://github.com/camunda/camunda/blob/main/docs/monorepo-docs/infrastructure-services.md) in the repository. See the [monorepo-docs-site README](https://github.com/camunda/camunda/blob/main/monorepo-docs-site/README.md) for instructions on how to contribute.

The services below are required by the monorepo, and are owned by the Infrastructure team (\#ask-infra).

## Secret Management: Vault

URL: [https://vault.int.camunda.com/](https://vault.int.camunda.com/ui/)

* A self-hosted [Hashicorp Vault](https://www.hashicorp.com/en/products/vault) instance.

For monorepo, it’s used to store secrets for GHA workflows (we’re discouraging the use of standard GitHub Actions Secrets). [Example](https://github.com/camunda/camunda/blob/4630b0e8830b146e796c09ee298df602fb449420/.github/workflows/preview-env-build-and-deploy.yml#L130).

Relevant internal docs:

* [CI Secret Management](https://github.com/camunda/camunda/wiki/CI-&-Automation#ci-secret-management)  
* [Vault Secret Management](https://confluence.camunda.com/spaces/HAN/pages/92446926/Vault+Secret+Management)  
* [CI Secrets Self-Service](https://confluence.camunda.com/spaces/HAN/pages/92447508/CI+Secrets+Self-Service) 

## CI: Self-Hosted GitHub Actions Runners

We’re using self-hosted runners to provide larger-than-standard GHA runners, at lower costs than GitHub would charge.

The provided runners are autoscaled based on demand and are run in the k8s clusters (GCP, AWS). Monorepo uses prod environment of the runners.

[Example](https://github.com/camunda/camunda/blob/4630b0e8830b146e796c09ee298df602fb449420/.github/workflows/optimize-release-optimize-c8-only.yml#L41) of how to use them.

Relevant internal docs:

* [GitHub Actions self-hosted runners](https://confluence.camunda.com/spaces/HAN/pages/123308536/Github+Actions+Self-Hosted+Runners)  
  * There you can see the list of available runners.  
* [Monorepo: Self-Hosted Runners](https://github.com/camunda/camunda/wiki/CI-&-Automation#ci-self-hosted-runners) 

## Dependency Management: Renovate

[Renovate](https://docs.renovatebot.com/configuration-options/) is used to create/merge PRs to bump the dependencies. We’re using SaaS version of it.

* [Example PR](https://github.com/camunda/camunda/pull/32706)

Relevant documentation:

* [Renovate](https://github.com/camunda/camunda/wiki/CI-&-Automation#renovate)

## Monitoring (CI Analytics)

Monorepo uses the prod environment of the following services.

### BigQuery

The [metrics collection](https://github.com/camunda/camunda/wiki/CI-&-Automation#metrics-collection) from the monorepo CI (CI Analytics) is using [GCP BigQuery](https://console.cloud.google.com/bigquery?inv=1&invt=AbyyIA&project=ci-30-162810&ws=!1m0) as a data sink.

### Prometheus

Metric collection system.

URL: [https://monitor.int.camunda.com/](https://monitor.int.camunda.com/)

* Collecting the metrics from various sources, e.g. self-hosted runners and GitHub merge queue  
* Alerting rules can set up for the metric violations

### Grafana

Metric visualization system. Uses Prometheus and BigQuery as data sources.

URL: [https://dashboard.int.camunda.com/](https://dashboard.int.camunda.com/) 

Relevant links:

* [Dashboard links](https://github.com/camunda/camunda/wiki/CI-&-Automation#visualization) for CI analytics data visualization (e.g. flaky tests).

## Infra Global GitHub Actions

In the monorepo CI we make use of the [camunda/infra-global-github-actions](https://github.com/camunda/infra-global-github-actions) reusable workflows and composite actions to avoid duplicating pipeline code and share some functionality with other parts of Engineering.