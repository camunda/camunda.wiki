# Release Procedure

Steps:
- [ ] [Set a calendar appointment](#set-a-calendar-appointment)
- [ ] [Atomix](#atomix)
- [ ] [Create release branch](#create-release-branch)
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [GitHub Release](#github-release)
- [ ] [Merge release to master and develop](#merge-release-to-master-and-develop)
- [ ] [Maven Central Release](#maven-central-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Spread the word](#spread-the-word)
- [ ] [Celebrate the release](#celebrate-the-release)
- [ ] [Choose the next release manager](#choose-the-next-release-manager)

## Set a calendar appointment

Zeebe is regularly release on the 1st Tuesday of the month. If this day is a holiday choose the next work day. Send a calendar appointment for the release to zeebe@camunda.com so the whole team is aware of the release date. Optional participants: infra@camunda.com and operate@camunda.com.

## Atomix

Check if Atomix needs to be released; if unsure, ask the in the #zeebe slack channel if anybody needs any changes from Atomix.

### Atomix Release

To perform an Atomix release, head over to Jenkins, and [start a new Atomix build of the develop branch](https://ci.zeebe.camunda.cloud/job/zeebe-io/job/atomix/job/develop/build?delay=0sec). Make sure to check the `RELEASE` checkbox, and set the versions properly: for now we always do alpha releases, so just increment the number.

## Create release branch

Zeebe uses a git flow process for doing releases. A week before the release
create a release branch which is named `release-X.Y.Z` based on `develop`.

This allows us to continue the development without adding unstable features to
the release. If there are still features hitting `develop` which should be part
of the release cherry-pick them from `develop` onto the release branch.

### Update Atomix dependency

Please look into `parent/pom.xml` for the property `version.atomix` and replace SNAPSHOT with the released version. You can push this change as an extra commit directly on the release branch.

## Check Preconditions

- There are no code problems on the release branch ([check ci](https://ci.zeebe.camunda.cloud/job/zeebe-io/job/zeebe/))

## Trigger the Release Build

Start the release pipeline of the Zeebe projects:
https://ci.zeebe.camunda.cloud/job/zeebe-release/

The parameters should be:

```
RELEASE_VERSION: 0.X.Y the version you want to release
DEVELOPMENT_VERSION: 0.Z.0-SNAPSHOT the next snapshot version
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: true if minor release, false for alpha releases or patch releases
IS_LATEST: true if you release the latest release, false if you build a patch release for an old version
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

If you haven't yet, download and install the [Zeebe Changelog tool](https://github.com/zeebe-io/zeebe-changelog), `zcl`. Additionally, you'll also need a Github 'Personal Access Token' that can be generated in [your Github's settings](https://github.com/settings/tokens). The token needs to have `public_repo` scope. For completeness, we will pass the token into `zcl` as a parameter but you can set it as an environment variable `GITHUB_TOKEN`.

Next, add the release labels to release's issues, specifying the previous and current release in place of `ZCL_FROM_REV` and `ZCL_TARGET_REV`, respectively. Run the following from zeebe repository folder:

```sh
zcl add-labels --token=GITHUB_TOKEN --from=ZCL_FROM_REV --target=ZCL_TARGET_REV --label='Release: ZCL_TARGET_REV'
```

This will add labels to the issues in GitHub. You can verify this step by looking at closed issues. They should now be tagged with the release.

After that, generate the change log entries for the release:

```sh
zcl generate --token=GITHUB_TOKEN --label='Release: ZCL_TARGET_REV'
```
This command will print markdown code to the console. You will need to manually insert this output into the release draft. See: https://github.com/zeebe-io/zeebe/releases

## Merge release to master and develop

If the release is done the changes should be merged to `master` (only for major/minor releases) and `develop` (for all releases). However, before doing so please change the Atomix version in `parent/pom.xml` back to SNAPSHOT as it was before the "Create release branch" step.

You can use the following commands:
```sh
git checkout release-XYZ
git pull origin release-XYZ

... 
  revert the Atomix version back to SNAPSHOT;
  commit your changes to the release branch
...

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
4. Mark each repository you want to release, which should be one for zeebe and one for atomix.

    >io.zeebe:*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Spread the Word
Announce the release in the Zeebe slack channel and notify Operate team about the release.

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
* Nico
* Peter
