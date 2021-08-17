# DEPRECATED: see https://github.com/camunda-cloud/zeebe/wiki/Release-protocol instead

# Release Procedure
[![Release Process](https://raw.githubusercontent.com/wiki/zeebe-io/zeebe/zeebe-release-process.png)](https://cawemo.com/share/1c115712-520f-4b9f-be10-e84ee8c56a58)


***

**NOTE: We now have a running process instance of the new release process on Camunda cloud.**

_Go to: Int stage > Zeebe and Operate Devs > [Zeebe-Releaser](https://console.cloud.ultrawombat.com/org/6ff582aa-a62e-4a28-aac7-4d2224d8c58a/cluster/96d2f6da-863d-41be-acf0-9669f5489349)_

**From here you can open Operate to see the status and as a release manager check Tasklist for your first tasks.**


***


Steps:
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Create release branch](#create-release-branch)
- [ ] [Setup Benchmark](#setup-benchmark)
- [ ] [Do the release](#do-the-release)
- [ ] [Maven Central Release](#maven-central-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Choose the next release manager](#choose-the-next-release-manager)
- [ ] [Spread the word](#spread-the-word)
- [ ] [Celebrate the release](#celebrate-the-release)
- [ ] [Set a calendar appointment](#set-a-calendar-appointment)

## Check Preconditions

- There are no code problems on the release branch ([check ci](https://ci.zeebe.camunda.cloud/job/camunda-cloud/job/zeebe/job/develop/))

## Create release branch

Zeebe uses a git flow process for doing releases. A week before the release,
create a release branch which is named `release-X.Y.Z` based on `develop`.
For alpha releases, create the release branch on Friday before the release and add a `-alphaX` to the release branch name.

This allows us to continue the development without adding unstable features to
the release. If there are still features hitting `develop` which should be part
of the release cherry-pick them from `develop` onto the release branch.

## Setup Benchmarks
Setup benchmarks for the created release branch and for the previous version as baseline, one week before the actual release. Follow the [instruction's of the Benchmark setup page](https://github.com/zeebe-io/zeebe/tree/develop/benchmarks/setup#how-to-configure-a-benchmark).
Observe over the week the benchmark and create new issues if you see some.

For alpha releases, set up the benchmark on Friday before the release and, on Monday, observe how the benchmark behaved over the weekend.

## Run QA Protocol
Select _Run with parameters_ in Jenkins for the release branch. Select _RUN QA_ and enter the template generation for the QA run to use.

Hints:
- The template generation is used to set the version of Operate/Elasticsearch for the QA run. This must be a generation which already exists in Cloud on Int stage. It should also fit to the version you release (so if the next release is 0.24.2 the template generation probably is 0.24.1). You can check which generations exist in the Int stage using the cloud console (check under 'Generations' in the Document of Truth).
- Jenkins will be notified of the result of the tests. If any test fails, the Jenkins build fails and test reports are available in the Google Sheet and a message is posted to Slack. Both Slack and Google Sheet contain a link to the build that started the QA run.
- If the build gets stuck, have a look at Operate to see whether any incidents were raised. This is the one missing loophole, because Jenkins has no way of knowing when incidents were created

## Do the release
<details>
<summary>Alpha Release</summary>

### Alpha Release

Steps:

- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)

#### Trigger the Release Build

Start the release pipeline of the Zeebe projects:
https://ci.zeebe.camunda.cloud/job/zeebe-release/

The parameters should be:

```
RELEASE_VERSION: 0.X.0-alphaZ the version you want to release
DEVELOPMENT_VERSION: 0.X.0-SNAPSHOT the next snapshot version
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: false for alpha releases or patch releases
IS_LATEST: false for alpha releases or patch releases
```

Click Build and wait for the pipeline to finish.

#### Test Release

Test the release. It should be available for download as a draft release on [GitHub](https://github.com/zeebe-io/zeebe/releases).
Run the get started and the quick start guide:

 * https://github.com/zeebe-io/zeebe-get-started-java-client
 * https://github.com/zeebe-io/zeebe-get-started-go-client
 * https://docs.camunda.io/docs/product-manuals/zeebe/deployment-guide/local/quickstart

</details>

<details>
<summary>Minor Release</summary>

### Minor Release

Steps:
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Merge release to master and develop](#merge-release-to-master-and-develop)
- [ ] [Create cloud deployment issue](#create-cloud-deployment-issue)
- [ ] [Perform dev/int rollout](#perform-devint-rollout)

#### Trigger the Release Build

Start the release pipeline of the Zeebe projects:
https://ci.zeebe.camunda.cloud/job/zeebe-release/

The parameters should be:

```
RELEASE_VERSION: 0.X.0 the version you want to release
DEVELOPMENT_VERSION: 0.Y.0-SNAPSHOT the next snapshot version
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: true
IS_LATEST: true
```

Click Build and wait for the pipeline to finish.

#### Test Release

Test the release. It should be available for download as a draft release on [GitHub](https://github.com/zeebe-io/zeebe/releases).
Run the get started and the quick start guide:

 * https://github.com/zeebe-io/zeebe-get-started-java-client
 * https://github.com/zeebe-io/zeebe-get-started-go-client
 * https://docs.camunda.io/docs/product-manuals/zeebe/deployment-guide/local/quickstart

Adjust the release version to the latest one and push it to the get-started repository master branch.
If you have to adjust any get started or quick-start please also adjust the docs
for it and push it to the release branch.

## Merge release to master and develop

If the release is done the changes should be merged to `master` (only for major/minor releases) and `develop` (for patch releases). 
 
> In case we disabled the upgrade test suite due to backwards incompatible changes, make sure to re-enable it them here.

- [ ] Commit any pending changes (e.g. enabling upgrade tests) to the release branch
- [ ] Create a PR with `master` as target (only for major/minor releases)
- [ ] Create a PR with `develop` as target

#### Create cloud deployment issue

Next step is to create an issue to roll out the new minor version to dev, int, and production.

First, create a new issue in the correct repository, and call it "new generation: Zeebe & Operate <VERSION>"

Use the following issue template when creating it. Make sure to replace `<CURRENT PRODUCTION VERSION>` with the current production version (e.g. `0.23.4`), and `<NEW VERSION>` with the released version (e.g. `0.24.0`).

<details><summary>Template</summary>

```
this ticket is all about rolling out this new version of zeebe and operate, including upgrading all affected clusters on camunda cloud 

---
key facts:

  - should be the new default? - yes, for all channels
  - upgradable existing generations? - yes, upgradeable from <CURRENT PRODUCTION VERSION>
---

- [ ] phase 0.0: <NEW VERSION> is the default for new clusters _on dev_
  - [ ] generation created: LINK HERE
  - [ ] green light from product-team
  - [ ] create new `<CURRENT PRODUCTION VERSION>` (!) cluster (later used for migration test:):  LINK HERE
  - [ ] set generation to be default for existing channels
- [ ] phase 0.1: <CURRENT PRODUCTION VERSION> are migrated to <NEW VERSION> _on dev_
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.dev.ultrawombat.com/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)
  - [ ] upgraded previously created `<CURRENT PRODUCTION VERSION>` cluster to the new generation and waited until it is getting healthy
  - [ ] upgrade all existing clusters from `<CURRENT PRODUCTION VERSION>` to `<NEW VERSION>`
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.dev.ultrawombat.com/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)

- [ ] phase 1.0: <NEW VERSION> is the default for new clusters _on int_
  - [ ] generation created: LINK HERE
  - [ ] green light from product-team
  - [ ] create new `<CURRENT PRODUCTION VERSION>` (!) cluster (later used for migration test:):  LINK HERE
  - [ ] create new `<NEW VERSION>` cluster in e2e org: 
    - Development - XS: LINK HERE
    - Production S: LINK HERE
    - Production M: LINK HERE
    - Production L: LINK HERE
  - [ ] confirmation e2e works for created cluster
  - [ ] set generation to be default for existing channels
- [ ] phase 1.1: <CURRENT PRODUCTION VERSION> are migrated to <NEW VERSION> _on int_
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.ultrawombat.com/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)
  - [ ] upgraded previously created `<CURRENT PRODUCTION VERSION>` cluster to the new generation and waited until it is getting healthy
  - [ ] upgraded affected cluster in e2e org to `<NEW VERSION>` and confirm the [e2e tests](https://grafana.internal.ultrawombat.com/d/LyetkKRUy/e2e-tests?orgId=1&refresh=30s) work at least as good as previously. ClusterIds:
      - Development XS: LINK HERE
      - Production S: LINK HERE
      - Production M: LINK HERE
      - Production L: LINK HERE
  - [ ] upgrade all existing clusters from `<CURRENT PRODUCTION VERSION>` to `<NEW VERSION>`
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.ultrawombat.com/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)

---

- [ ] phase 2.0: <NEW VERSION> is the default for new clusters _on prod_
  - [ ] generation created: LINK HERE
  - [ ] create new `<CURRENT PRODUCTION VERSION>` (!) cluster (later used for migration test:): LINK HERE
  - [ ] create a new `<NEW VERSION>` cluster: LINK HERE
  - [ ] set generation to be default for existing channels
- [ ] phase 2.1: `<CURRENT PRODUCTION VERSION>` are migrated to `<NEW VERSION>` _on prod_
  - [ ] move `cluster for migration test` and confirm it is happy
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.camunda.io/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)
  - [ ] migrate `Internal` sales plan clusters
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.camunda.io/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)
  - [ ] migrate all others exception the `Paid` sales plan
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.camunda.io/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)
  - [ ] migrate `Paid` sales plan
  - [ ] [Wait until there are no unhealthy clusters anymore](https://grafana.internal.camunda.io/d/12ht7OvG1/cluster-status?orgId=1&refresh=5s&from=now-30m&to=now)

---
  - [ ] clean up: remove no longer needed e2e-clusters on int
```

</details>

#### Perform dev/int rollout

Following the above, perform phase 0 and phase 1. If need be, do pull in people from the different teams to resolve any questions and/or issues.

</details>

## Maven Central Release

1. Go to [Maven Central](https://s01.oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Maven+Central+Release) under 'Maven Central Release'
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Zeebe staging repositories there.
4. Mark the repository you want to release, which should be one for zeebe.

    >io.camunda:zeebe*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Github Release

If you haven't yet, download and install the [Zeebe Changelog tool](https://github.com/zeebe-io/zeebe-changelog), `zcl`. Additionally, you'll also need a Github 'Personal Access Token' that can be generated in [your Github's settings](https://github.com/settings/tokens). The token needs to have `public_repo` scope. For completeness, we will pass the token into `zcl` as a parameter but you can set it as an environment variable `GITHUB_TOKEN`.

Next, add the release labels to release's issues, specifying the previous and current release in place of `ZCL_FROM_REV` (the last minor/bug-fix version) and `ZCL_TARGET_REV` (the version that is released), respectively. `ZCL_FROM_REV` and `ZCL_TARGET_REV` should be replaced with the tag name.

Run the following from zeebe repository folder:

```sh
zcl add-labels --token=GITHUB_TOKEN --from=ZCL_FROM_REV --target=ZCL_TARGET_REV --label='Release: ZCL_TARGET_REV' --org camunda-cloud --repo zeebe
```

This will add labels to the issues in GitHub. You can verify this step by looking at closed issues. They should now be tagged with the release.

After that, generate the change log entries for the release:

```sh
zcl generate --token=GITHUB_TOKEN --label='Release: ZCL_TARGET_REV' --org camunda-cloud --repo zeebe
```
This command will print markdown code to the console. You will need to manually insert this output into the release **draft**. See: https://github.com/zeebe-io/zeebe/releases

## Prepare the next stable branch

If you performed a new minor release, you should create a new `stable/0.x` branch. This branch will be used for patch releases for that particular version. To do that, first checkout the newly created tag. For example, if you just released 0.30.0, run `git checkout 0.30.0`, and create a new stable branch based on this.

```shell
git checkout 0.x.0
git checkout -b stable/0.x
```

Next step is to prepare the next release version. Update all project manifests (`pom.xml`) to point to the next micro release. In the previous example, that would mean updating all the project versions to be `0.30.1-SNAPSHOT`. You can use the release plugin for this:

```shell
mvn release:update-versions -DdevelopmentVersion=0.x.1-SNAPSHOT
```

Once done, commit those changes to your new stable branch, e.g.

```shell
git commit -am"chore(project): prepare for next release"
```

Then push the branch to upstream.

```shell
git push --set-upstream origin stable/0.x
```

## Choose the next Release Manager

Should be chosen by round-robin of the candidate list and announced in the slack channel or the daily:

* Philipp
* Christopher
* Nicolas
* Deepthi
* Peter
* Miguel
* Nico


## Spread the Word
Announce the release in the Zeebe slack channel and notify Operate team about the release.

```
Hey Team :wave:,
:zeebe: 0.X.0 is released :tada:
Next release manager is: mate :construction_worker:
Feel free to join the Zoom room and celebrate the release :tada:
```

## Celebrate the Release

Make an appointment for the team at the bar around 4/5pm or via zoom to have a beverage of their choice. Talk about new features and the next steps.

## Set a calendar appointment

Zeebe is regularly release on the 1st Tuesday of the month. If this day is a holiday choose the next work day. Send a calendar appointment for the release to zeebe@camunda.com so the whole team is aware of the release date. Optional participants: infra@camunda.com and operate@camunda.com.

Example message:

```
Hey all,

we will build a new Zeebe release: 0.X.0-alphaY.

Release manager is: MATE

Have a nice week!
```

If it is a minor/patch release, set another calendar appointment for the Cloud production roll out. Set for the same day as the release announcement.
