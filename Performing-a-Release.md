# Release Procedure

Steps:
- [ ] [Set a calendar appointment](#set-a-calendar-appointment)
- [ ] [Create release branch](#create-release-branch)
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Merge release to master and develop](#merge-release-to-master-and-develop)
- [ ] [Maven Central Release](#maven-central-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Celebrate the release](#celebrate-the-release)
- [ ] [Choose the next release manager](#choose-the-next-release-manager)

## Set a calendar appointment

Zeebe is regularly release on the 1st Tuesday of the month. If this day is a holiday choose the next work day. Send a calendar appointment for the release to zeebe@camunda.com so the whole team is aware of the release date.

## Create release branch

Zeebe uses a git flow process for doing releases. A week before the release
create a release branch which is named `release-X.Y.Z` based on `develop`.

This allows us to continue the development without adding unstable features to
the release. If there are still features hitting `develop` which should be part
of the release cherry-pick them from `develop` onto the release branch.

## Check Preconditions

- There are no code problems on the release branch ([check ci](https://hq2.camunda.com/jenkins/zeebe/))

## Trigger the Release Build

Start the release pipeline of the Zeebe projects:
https://hq2.camunda.com/jenkins/zeebe/view/Release/job/zeebe-RELEASE-pipeline/build?delay=0sec

The parameters should be:

```
RELEASE_VERSION: 0.X.Y the version you want to release
DEVELOPMENT_VERSION: 0.Z.0-SNAPSHOT the next snapshot version
IS_LATEST: true if you release the latest release, false if you build a patch release for an old version
PUSH_CHANGES: true
USE_LOCAL_CHECKOUT: false
SKIP_DEPLOY_TO_MAVEN_CENTRAL: false
SKIP_DEPLOY_TO_CAMUNDA_NEXUS: false
```

Click Build and wait for the pipeline to finish.

## Test Release

Test the release.
Run the get started and the quick start guide:

 * https://github.com/zeebe-io/zeebe-get-started-java-client
 * https://github.com/zeebe-io/zeebe-get-started-go-client
 * https://docs.zeebe.io/introduction/quickstart.html

Adjust the release version to the latest one and push it to the get-started repository master branch.
If you have to adjust any get started or quick-start please also adjust the docs
for it and push it to the release branch.

## Github Release

Adjust description to contain the changelog of the release on GitHub:

- https://github.com/zeebe-io/zeebe/releases

For the Zeebe release you can use the generated [changelog](https://github.com/zeebe-io/zeebe/blob/develop/CHANGELOG.md), please clean up the changelog and commit it to the release branch.

## Merge release to master and develop

If the release is done the changes should be merged to `master` and `develop`.

You can use the following commands:
```sh
git checkout release-XYZ
git pull origin release-XYZ
git checkout master
git pull origin master
git merge --no-ff release-XYZ
git push origin master

git checkout develop
git pull origin develop
git merge --no-ff release-XYZ
git push origin develop

git push origin :release-XYZ 
```

## Maven Central Release

1. Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Maven+Central+Release) under 'Maven Central Release'
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Zeebe staging repositories there.
4. Mark each repository you want to release, which should be only a single one.

    >io.zeebe:*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Celebrate the Release

Make an appointment for the team at the bar around 4/5pm to have a beverage of their choice. Talk about new features and the next steps.

## Choose the next Release Manager

Should be chosen by round-robin of the candidate list and announced in the slack channel or the daily:

* Philipp
* Christopher
* Sebastian
* Nicolas
* Deepthi
* Miguel
