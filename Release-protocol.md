# Release protocol

This page describes how to perform a release of Zeebe from start to finish, including pre- and post- release tasks. Should you have any questions about the process, ask the Zeebe tech lead and/or engineering manager.

> Release types are based on the semantic version increment: 1.0.1 to 1.0.2 is called a patch release, whereas 1.0.0 to 1.1.0 is a minor release. Certain tasks will only apply to certain release types: for example, blog posts are only required for major and minor releases, or long-running benchmarks are _not_ required for patch releases. Make sure to read carefully each section to know if a step is required for the version you are trying to release.

## Cadence

The Zeebe team follows the following release cadence based on the version increment being released.

- Alpha release: monthly, on the first Tuesday of the month, _except when building a new minor release_.
- Patch release: monthly, on the first day of the month.
- Minor release: quarterly, on the first Tuesday of the month.

> Major releases are not built on a specific cadence but following the product roadmap. They will typically be preceded by a series of release candidates, also released on an ad-hoc basis.

## Release train

Zeebe is part of the Camunda Cloud release train. This means that we do not (barring exceptions) release Zeebe by itself, but rather always perform releases in synch with the rest of Camunda Cloud, mostly to simplify versioning and compatibilities between Camunda Cloud products. Since Zeebe is typically the first to perform its release (due to dependency ordering), the Zeebe release manager is not the one in charge of announcing the release, or publishing the Github release page.

## Overview

[![Release Process](https://user-images.githubusercontent.com/43373/127461233-e43fd4f3-39cd-438f-8223-c961df354896.png)](https://cawemo.com/share/1c115712-520f-4b9f-be10-e84ee8c56a58)

> NOTE: Each task is followed by a small note in brackets, e.g. `[*]` or `[MAJOR, MINOR]`. This indicates that the step is applicable either to the specific release type, e.g. `[MAJOR, MINOR]` is only for major or minor releases, or to all release types `[*]`. Additionally, at the beginning of each task subsection, there will be a small note specifying release type differences.

Pre-release tasks:

- [ ] [Create release branch](#create-release-branch) [*]
- [ ] [Collect blog post input](#collect-blog-post-input) [MAJOR, MINOR]
- [ ] [Perform quality assurance](#perform-quality-assurance) [*]
  - [ ] [Run the CI pipeline](#run-the-ci-pipeline) [*]
  - [ ] [Run the Testbench QA](#run-the-testbench-qa) [*]
  - [ ] [Setup a long-running benchmark](#setup-a-long-running-benchmark) [MAJOR, MINOR, ALPHA]

Release tasks:

- [ ] [Run the release pipeline](#run-the-release-pipeline) [*]
- [ ] [Release the Maven artifacts](#release-the-maven-artifacts) [*]

Post release tasks:

- [ ] [Generate the changelog](#generate-the-changelog) [*]
- [ ] [Notify the other teams](#notify-the-other-teams) [*]
- [ ] [Update the getting started guide](#update-the-getting-started-guide) [MAJOR, MINOR, PATCH]
- [ ] [Merge the release branch](#merge-the-release-branch) [MAJOR, MINOR, PATCH]
- [ ] [Prepare the next stable branch](#prepare-the-next-stable-branch) [MAJOR, MINOR]
- [ ] [Prepare the release blog post](#prepare-the-release-blog-post) [MAJOR, MINOR]
- [ ] [Clean up](#clean-up) [MAJOR, MINOR, ALPHA]
- [ ] [Build the benchmark images](#build-the-benchmark-images) [*]
- [ ] [Update benchmarks](#update-benchmarks) [*]
- [ ] [Choose the next release manager](#choose-the-next-release-manager) [MAJOR, MINOR, ALPHA]
- [ ] [Set a calendar appointment](#set-a-calendar-appointment) [MAJOR, MINOR, ALPHA]
- [ ] [Celebrate the release](#celebrate-the-release) [MAJOR, MINOR, ALPHA]

## Pre-release tasks

> The following tasks are meant to be executed _before_ any of the final artifacts are built.

### Create release branch

> - PATCH: on the day of the release.
> - ALPHA: Friday before the release.
> - MINOR: a week before the release.

The first step is to freeze the code that will be used to build the release. In order to do so, first check out the branch against which we will base the new release branch. In the case of an ALPHA or MINOR release, this will be `develop`. In the case of a PATCH release, this will be `stable/MAJOR.MINOR`, where `MAJOR.MINOR` is the version we want to build a patch release for. 

<details><summary>Patch release</summary>

```sh
git checkout stable/MAJOR.MINOR
git fetch --all
git rebase
git checkout -b release-MAJOR.MINOR.PATCH
git push -u origin release-MAJOR.MINOR.PATCH
```

</details>

<details><summary>Major, minor, and alpha release</summary>

```sh
git checkout develop
git fetch --all
git rebase
git checkout -b release-MAJOR.MINOR.PATCH
git push -u origin release-MAJOR.MINOR.PATCH
```

</details>

This allows us to continue the development without adding unstable features to the release. While the code is frozen, it's still possible to back port and/or cherry-pick bug fixes into the release branch. For everything else (e.g. refactoring, clean up, features), the rule of thumb is not to do it, but it can be decided on a case-by-case basis with the tech lead.

### Collect blog post input

> - ALPHA: skip.
> - PATCH: skip.
>
> This step is only applicable for MAJOR and MINOR releases. We do not write blog posts for patch or alpha releases.

The next step is to prepare a document where you can gather the team's blog post input asynchronously. Create a new document [here](https://drive.google.com/drive/folders/1DTIeswnEEq-NggJ25rm2BsDjcCQpDape?usp=sharing) titled `Zeebe & Operate X.Y.Z Release Notes`. Once done, share it with the team and remind them to add their notes for the upcoming `X.Y.Z` release in there. You will be using this document later in order to write the blog post.

### Perform quality assurance

As release manager, it's your job to ensure that the upcoming release passes our QA test suite. This consists of verifying a few things, which varies based on the release type.

#### Run the CI pipeline

> - ALPHA: release day.
> - PATCH: release day.
> - MINOR: one week before the release, and every time anything new is backported.

Our CI pipeline runs in an internal Jenkins, [here](https://ci.zeebe.camunda.cloud/job/camunda-cloud/job/zeebe/). The first thing you want to verify after creating the release branch is to verify that it builds and passes our CI pipeline. While it may take a little bit, eventually there will be a new Jenkins job which is building your branch, typically at the following URL: https://ci.zeebe.camunda.cloud/job/camunda-cloud/job/zeebe/job/release-X.Y.Z/. The job should already be building automatically after you pushed the branch, but if it isn't, you can always start a new build manually by clicking on `Run with parameters` and keeping the defaults.

You should verify that the latest build is green. If there are any non-green builds, you should analyze them and understand if they can be ignored. For example, `ABORTED` builds (grey) can be ignored, but should be retried - these typically indicate the node running the build was restarted mid-way. Red builds should be analyzed, but at times there may be a known flaky tests which should not block the release. If in doubt, ask your tech lead for advice.

Another thing to verify is that the number of tests that Jenkins reports it ran more or less matches the number that it reports for the `develop` branch. This is important to ensure that we did not lose test coverage due to build and/or pipeline changes.

#### Run the Testbench QA

> - ALPHA: release day.
> - PATCH: release day.
> - MINOR: one week before the release, and every time anything new is backported.

We make heavy use of [Testbench](https://github.com/zeebe-io/zeebe-cluster-testbench) for our QA as well, and we want to run those tests against the release branch as well. From the Jenkins job, start a new build via `Run with parameters`, but this time check `SKIP_VERIFY` and also check `RUN_QA`. This will start a build which will skip the normal automated tests (which we ran in the previous step), and instead just stage the release artifacts and run the tests in Camunda Cloud. You can then track the tests in [Operate](https://bru-1.operate.ultrawombat.com/383e5e2d-05a9-4feb-9926-02f538aa80ea/) - filter the running instances by businessKey, with the value being the Jenkins build URL. 

You will find the final test results [here](https://docs.google.com/spreadsheets/d/1ruQ1zmOj_Wed-WqDOU69wF79hsBHce5CvUAF5UEbC20/edit#gid=0), again tagged with the same business key. Make sure that the tests all pass! If some of them are failing, verify with your tech lead whether or not these are blockers for the release.

Hints:
- The QA run will use the Zeebe image built by Jenkins from your branch. However, it needs to know the equivalent Operate, Tasklist, Elasticsearch, etc., versions to use in conjunction when spinning up a new cluster in the cloud. To solve this, we specify a _template_ generation which has all these things.
- The template generation is used to set the version of Operate/Elasticsearch for the QA run. This must be a generation which already exists in Cloud on Int stage. It should also fit to the version you release (so if the next release is 0.24.2 the template generation probably is 0.24.1). You can check which generations exist in the Int stage using the cloud console (check under 'Generations' in the Document of Truth).
- Jenkins will be notified of the result of the tests. If any test fails, the Jenkins build fails and test reports are available in the Google Sheet and a message is posted to Slack. Both Slack and Google Sheet contain a link to the build that started the QA run.
- If the build gets stuck, have a look at Operate to see whether any incidents were raised. This is the one missing loophole, because Jenkins has no way of knowing when incidents were created

#### Setup a long running benchmark

> - PATCH: skip.
> - ALPHA: Friday before the release.
> - MINOR: one week before the release date. Recreate it if anything new is backported.

Set up a long running benchmark for the release branch. This lets us observe stability and performance changes over a longer period of time than the tests would typically show. For minor and alpha releases, we can use the medic benchmarks as baseline for comparison.

To do so, checkout your release branch (if you haven't already), and navigate to the root of the project. We will use the `createBenchmark.sh` script found at the root of the project. [Make sure you've already followed the instructions on how to setup a benchmark once, and have all the tools prepared](https://github.com/camunda-cloud/zeebe/tree/develop/benchmarks).

This script does the following:

1. Build the current branch
2. Build the docker dev image
3. Publish the docker image
4. Sets up a new namespace
5. Configures the benchmark
6. Deploys the benchmark

> NOTE: if you have saved the zeebe-cluster context with a different name, update the `kubectx` command below for it. The important part is to ensure you are on the right context, as the script below will create Kubernetes resources.

```sh
kubectx gke_zeebe-io_europe-west1-b_zeebe-cluster
./createBenchmark.sh release-MAJOR-MINOR-PATCH-ALPHA
```

The whole thing should take a few minutes to start. Verify that it is started by checking the [Grafana instance](http://34.77.165.228) for your namespace.

As release manager, you should then monitor that benchmark daily until the release day, and react to any strange behavior and/or failures. Consult the team if unsure whether something is a release blocker or not.

## Release tasks

> The following tasks are meant to be executed on the day of the release, and assume pre-release tasks have been completed successfully beforehand.

### Run the release pipeline

The Zeebe release pipeline runs on the same Jenkins instance as the CI pipeline, [here](https://ci.zeebe.camunda.cloud/job/zeebe-release/).  The pipeline itself lives in the Zeebe repository, [here](https://github.com/camunda-cloud/zeebe/blob/develop/.ci/pipelines/release_zeebe.groovy). In short, it will build the release branch, stage and deploy Maven and Docker artifacts, tag the release, and update the version for the next development iteration. 

[Create a new build](https://ci.zeebe.camunda.cloud/job/zeebe-release/build?delay=0sec), and fill in the parameters accordingly.

<details><summary>Alpha release</summary>

```
RELEASE_VERSION: MAJOR.MINOR.0-ALPHA
DEVELOPMENT_VERSION: MAJOR.MINOR.0-SNAPSHOT
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: false
IS_LATEST: false
```

</details>

<details><summary>Patch release</summary>

> NOTE: here the development version is MAJOR.MINOR.PATCH+1-SNAPSHOT. So if you have your release version is `1.2.1`, then the next development version will be `1.2.2-SNAPSHOT`.

> NOTE: if you are release a patch release for the latest minor release, then `IS_LATEST` should be set to `true`.

```
RELEASE_VERSION: MAJOR.MINOR.PATCH
DEVELOPMENT_VERSION: MAJOR.MINOR.PATCH+1-SNAPSHOT
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: false
IS_LATEST: false
```

</details>

<details><summary>Minor release</summary>

> NOTE: here the development version is MAJOR.MINOR+1.0-SNAPSHOT. So if you have your release version is `1.2.0`, then the next development version will be `1.3.0-SNAPSHOT`.

```
RELEASE_VERSION: MAJOR.MINOR.0
DEVELOPMENT_VERSION: MAJOR.MINOR+1.0-SNAPSHOT
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: false
IS_LATEST: true
```

</details>

Click `Build` to start the release process, and wait until the pipeline finishes successfully.

Hints:
- Sometimes the release process will fail. It's currently necessary to manually rollback the changes before restarting again. To roll back the changes, you will need to delete any tags that the job may have created (you can do so via the Github Web UI), and also drop the additional commits that the job added on the release branch, such that it's in the state it was before running the job. You may also have to drop the Maven artifacts on Maven central, [here](https://s01.oss.sonatype.org/).
- If unsure about anything, ask the team and/or your tech lead.

### Release the Maven artifacts

Once the pipeline was successfully finished, the Docker artifacts will already be available publicly. We now have to release the Maven central ones.

1. Go to [Maven Central](https://s01.oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Maven+Central+Release) under 'Maven Central Release'
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Zeebe staging repositories there.
4. Mark the repository you want to release, which should be one for zeebe.

    >io.camunda:zeebe*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Post-release tasks

> The following tasks should be executed only once the (pre-)release tasks have all been successfully executed, and should be executed on the same day as the release.

### Generate the changelog

If you haven't yet, download and install the [Zeebe Changelog tool](https://github.com/zeebe-io/zeebe-changelog), `zcl`. Additionally, you'll also need a Github 'Personal Access Token' that can be generated in [your Github's settings](https://github.com/settings/tokens). The token needs to have `public_repo` scope. For completeness, we will pass the token into `zcl` as a parameter but you can set it as an environment variable `GITHUB_TOKEN`.

Before continuing, make sure to fetch the latest changes from the repository, as otherwise you may not get the right change log.

```sh
git fetch --all --tags
git checkout release-MAJOR.MINOR.PATCH-ALPHA
git rebase
```

Next, add the release labels to release's issues, specifying the previous and current release in place of `ZCL_FROM_REV` and `ZCL_TARGET_REV`, respectively. `ZCL_TARGET_REV` should be replaced with the tag name for the version you are releasing, and `ZCL_FROM_REV` should be replaced as the tag name for the previous version, based on the release type:

- ALPHA: the tag for the latest alpha on the current minor version. e.g. if you're releasing 1.2.0-alpha2, then `ZCL_FROM_REV=1.2.0-alpha1`. If there was no alpha version yet, then it would be the previous minor version. e.g. if you're releasing 1.2.0-alpha1, then `ZCL_FROM_REV=1.1.0`
- PATCH: the tag for the previous patch version on the same minor branch. e.g. if you're releasing 1.2.3, then `ZCL_FROM_REV=1.2.2`.
- MINOR: the tag for the previous minor version. e.g. if you're releasing 1.3.0, then `ZCL_FROM_REV=1.2.0`.

> As there may be many patch release on a single version, it's simpler for users to take the change log as the list of changes from version X since version X-1, as otherwise they would have to figure out where the versions branched off.

Run the following from zeebe repository folder:

```sh
zcl add-labels --token=GITHUB_TOKEN --from=ZCL_FROM_REV --target=ZCL_TARGET_REV --label='Release: ZCL_TARGET_REV' --org camunda-cloud --repo zeebe
```

This will add labels to the issues in GitHub. You can verify this step by looking at closed issues. They should now be tagged with the release.

After that, generate the change log entries for the release:

```sh
zcl generate --token=GITHUB_TOKEN --label='Release: ZCL_TARGET_REV' --org camunda-cloud --repo zeebe
```
This command will print markdown code to the console. You will need to manually insert this output into the release **draft**. See: https://github.com/camunda-cloud/zeebe/releases

### Notify the other teams

There's a few teams at Camunda that need to be made aware when there is a new Zeebe version. You should notify them via Slack:

- [Zeebe](https://camunda.slack.com/archives/CSQ2E3BT4)
- [Operate & Tasklist](https://camunda.slack.com/archives/C9B5270DA)
- [Shared Services](https://camunda.slack.com/archives/CRQAL5A1M)
- [Optimize](https://camunda.slack.com/archives/C55U06YRG)

```
Hi :wave: team! There is a new Zeebe version MAJOR.MINOR.PATCH-ALPHA available that you can test against.
```

### Update the getting started guide

> - ALPHA: skip.

Update the [getting started guide](https://github.com/camunda-cloud/camunda-cloud-get-started). At the very least, this means updating the default Zeebe version in POM files and any Docker (or docker-compose) files accordingly. Additionally, for minor and major releases, you may have to update the code such that it builds and all the examples work successfully. Finally, make sure that the examples do not use deprecated code as well.

To do so, make sure to clone the repository locally. Checkout a new branch, `zeebe-release-MAJOR.MINOR.PATCH-ALPHA`, and commit your changes to it. Then open a new PR for it, and assign it to another Zeebe team member. They will review and merge it.

### Merge the release branch

> - ALPHA: skip.

As the release job produces some additional commits, we need to merge them back into our development branch. _This should be the same base branch as the one you used when creating the release branch at the very beginning_. So for alpha, minor, and major releases, this will be `develop`. For patch releases, this will be the appropriate `stable/MAJOR.MINOR` branch.

Before opening a PR, in case we disabled the upgrade test suite due to backwards incompatible changes, make sure to re-enable it them here, and commit these changes. Now, create a PR for the release branch targeting this base branch, and assign someone from the Zeebe team to review it.

**If you just released the latest version, then also create a PR for your release branch to `master`. This ensures that anybody hitting `master` will always see the latest stable version of the code.**

### Prepare the next stable branch

> - ALPHA: skip.
> - PATCH: skip.

If you performed a new minor or major release, you should create a new `stable/0.x` branch. This branch will be used for patch releases for that particular version. To do that, first checkout the newly created tag. For example, if you just released 0.30.0, run `git checkout 0.30.0`, and create a new stable branch based on this.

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

### Prepare the release blog post

> - ALPHA: skip.
> - PATCH: skip.

From the input you collected previously, you should now create a blog post [here](https://drive.google.com/drive/folders/1fp245v_MuoLCvdoiTGQI2SpOTzgffGMd), titled `Zeebe & Operate MAJOR.MINOR Release` (assuming it doesn't already exist). You can use the previous version's blog post as a starting point, and replace its contents. You should only focus on the Zeebe content, and not the Operate one.

> NOTE: the blog post is published once both teams have written their sides; as such, there's nothing else for you to do here. Once Operate has finished with it, Marketing will proof-read and publish it.

### Clean up

> - PATCH: skip.

For ALPHA, MINOR, and MAJOR releases, one of the pre-release tasks was to create a long running benchmark. As the release is finished, we now need to clean up this benchmark. The simplest way is to delete the namespace we created previously.

Switch to the right context, and delete the namespace:

```sh
kubectx gke_zeebe-io_europe-west1-b_zeebe-cluster
kubectl delete namespace release-xyz
```

### Build the benchmark images

Next step is to build the worker and starter images we use for our continuous load tests. First, checkout the tag you just released, then navigate to the benchmark project folder, and from there we can build and push the images.

```sh
export ZEEBE_VERSION=MAJOR.MINOR.PATCH-ALPHA
export DOCKER_BUILDKIT=1
git checkout $ZEEBE_VERSION
cd benchmarks/project
docker build -t "gcr.io/zeebe-io/starter:$ZEEBE_VERSION" --target starter .
docker push "gcr.io/zeebe-io/starter:$ZEEBE_VERSION"
docker build -t "gcr.io/zeebe-io/worker:$ZEEBE_VERSION" --target worker .
docker push "gcr.io/zeebe-io/worker:$ZEEBE_VERSION"
docker build -t "gcr.io/zeebe-io/all-in-one:$ZEEBE_VERSION" --target all-in-one .
docker push "gcr.io/zeebe-io/all-in-one:$ZEEBE_VERSION"
```

### Update benchmarks

As part of our continuous testing efforts, we also run long running load tests for the various supported versions:

- One benchmark for the latest alpha version
- One benchmark for each supported minor version (updated to their latest patch release)

Once a new version is released, we need to update all of these benchmarks depending on the release type. _Only execute the steps below for the release type that you are performing!_

Long running benchmark deployments can be found in the main repository by checking out the branch `medic-cw-benchmarks`, under `benchmarks/setup`. There you will find a folder with the name of the benchmark. Each release benchmark is prefixed with `release-`, and then the version _with dashes instead of periods as separator_, e.g. `release-1-0-1` or `release-2-3-1-alpha1`. [See our documentation for more](https://github.com/camunda-cloud/zeebe/tree/develop/benchmarks/setup).

As a first step, checkout this branch and navigate there. Then set the Kubernetes context to the long running cluster, where the long running load tests live.

```sh
git checkout medic-cw-benchmarks
cd benchmarks/setup
kubectx gke_zeebe-io_europe-west1-b_zeebe-long-running
```

#### ALPHA

If performing an alpha release, the first step is to remove the load test for the previous alpha release. From the `benchmarks/setup` folder, we can use the script `./deleteBenchmark.sh` for this.

```sh
./deleteBenchmark.sh release-MAJOR-MINOR-ALPHA
```

For example, if you're releasing `1.2.0-alpha2`, then you would be deleting the previous `1.2.0-alpha1` benchmark, e.g. `./deleteBenchmark release-1-2-alpha1`.

Once done, we need to create a new benchmark for your version.

```sh
./newBenchmark.sh release-MAJOR-MINOR-ALPHA
```

Then update the Zeebe, worker, and starter image tags. Navigate to your benchmark folder, and from there:

- Open `zeebe-values.yaml`
- Set `image.tag` to `MAJOR.MINOR.PATCH-ALPHA`, e.g. `1.1.2`
- Save and exit
- Open `worker.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/worker:MAJOR.MINOR.PATCH-ALPHA`
- Save and exit
- Open `starter.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/starter:MAJOR.MINOR.PATCH-ALPHA`
- Save and exit

Then start the benchmark. Verify that it's running properly by [checking the long-running Grafana](http://35.189.240.202)

```sh
make zeebe worker starter
```

#### PATCH

If performing a patch release, simply update the existing benchmark for the same minor version. This means, if you are releasing 1.1.2, then you would update the existing 1.1.1 benchmark. To update a benchmark, navigate to the existing benchmark folder (in our example, you would go to `release-1-1`). From there, update the Zeebe image tag.

- Open `zeebe-values.yaml`
- Set `image.tag` to `MAJOR.MINOR.PATCH-ALPHA`, e.g. `1.1.2`
- Save and exit
- Open `worker.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/worker:MAJOR.MINOR.PATCH-ALPHA`
- Save and exit
- Open `starter.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/starter:MAJOR.MINOR.PATCH-ALPHA`
- Save and exit

Afterwards, we need to update the Helm release by running the following. Be sure the update the version in the release name, e.g. `release-1-1`.

```sh
helm upgrade release-MAJOR-MINOR camundacloud/zeebe-cluster-helm --reuse-values -f zeebe-values.yaml --skip-crds
make worker starter
```

If you need to update the clients, you will also have to update the `starter.yaml` and `worker.yaml`, updating their image tags as well. Refer to the benchmarks documentation for this. But for patch releases, this shouldn't be necessary in most cases.

Verify that it's running properly by [checking the long-running Grafana](http://35.189.240.202)

#### MINOR

If you're performing a minor release, the first step is to delete the oldest minor load test - that is, for the version which will stop being supported. From the `benchmarks/setup` folder, we can use the script `./deleteBenchmark.sh` for this.

```sh
./deleteBenchmark.sh release-MAJOR-MINOR
```

For example, with our current 3 months release cadence, if you're releasing `1.2.0`, then you would be deleting the previous `1.0.0` benchmark, e.g. `./deleteBenchmark release-1-0`.

Once done, we need to create a new benchmark for your version.

```sh
./newBenchmark.sh release-MAJOR-MINOR
```

Then update the Zeebe, worker, and starter image tags. Navigate to your benchmark folder, and from there:

- Open `zeebe-values.yaml`
- Set `image.tag` to `MAJOR.MINOR.0`, e.g. `1.1.0`
- Save and exit
- Open `worker.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/worker:MAJOR.MINOR.0`
- Save and exit
- Open `starter.yaml`
- Set `spec.template.spec.containers[0].image` to `gcr.io/zeebe-io/starter:MAJOR.MINOR.0`
- Save and exit

Then start the benchmark.

```sh
make zeebe worker starter
```

Verify that it's running properly by [checking the long-running Grafana](http://35.189.240.202)

#### Commit the benchmark files

At the end, when the benchmark is running correctly, remember to commit the benchmark setup files.

```sh
git add release-MAJOR-MINOR-ALPHA
git commit -m"test(benchmark): setup MAJOR.MINOR.PATCH.ALPHA benchmark"
git push
```

### Choose the next release manager

> - PATCH: skip.

Should be chosen by round-robin of the candidate list and announced in the slack channel or the daily.

* Philipp
* Christopher
* Nicolas
* Deepthi
* Peter
* Nico

### Set a calendar appointment

> - PATCH: skip.

Go to Outlook, and create a new calendar appointment for the next applicable release (either ALPHA or MINOR), where X.Y.Z would be the next version:

```
Zeebe Release X.Y.Z

Hey all,

we will build a new Zeebe release: 0.X.0-alphaY.

Release manager is: RELEASE-MANAGER

Have a nice week!
```

Make sure to invite the next release manager as required, and the following as optional:

- zeebe@camunda.com
- operate@camunda.com
- sre@camunda.com

### Schedule the code freeze

> - PATCH: skip.
> - MAJOR: skip.

In order to avoid forgetting about the release or the code freeze, you should also schedule a calendar appointment for the code freeze. This will also ensure the release manager can start their pre-release tasks on time.

Go to Outlook, and create a new calendar appointment for the next applicable release (either ALPHA or MINOR), based on the release type:

- `ALPHA`: if the next release is an alpha release, schedule the code freeze for the Friday before the release day.
- `MINOR`: if the next release is a minor release, schedule the code freeze for the Monday on the week before the release day.

### Celebrate the release

Make an appointment for the team at the bar around 4/5pm or via zoom to have a beverage of their choice. Talk about new features and the next steps.

