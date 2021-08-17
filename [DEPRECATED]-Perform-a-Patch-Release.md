# DEPRECATED: see https://github.com/camunda-cloud/zeebe/wiki/Release-protocol instead

***

**NOTE: We now have a running process instance of the new release process on Camunda cloud.**

_Go to: Int stage > Zeebe and Operate Devs > [Zeebe-Releaser](https://console.cloud.ultrawombat.com/org/6ff582aa-a62e-4a28-aac7-4d2224d8c58a/cluster/96d2f6da-863d-41be-acf0-9669f5489349)_

**From here you can open Operate to see the status and as a release manager check Tasklist for your first tasks.**


***

# Release Procedure

Steps:
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Check Last Release](#check-last-release)
- [ ] [Create Release Branch](#create-release-branch)
- [ ] [Check CI](#check-ci)
- [ ] [Trigger Release](#trigger-release)
- [ ] [Maven Central Release](#maven-central-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Copy Operate Artifacts](#copy-operate-artifacts)
- [ ] [Publish Release](#publish-release)

## Check Preconditions

Are all PR's, which are related to the patch release, merged to the `stable/0.X` branch?

## Check Last Release

Check what was the last patch release version for that minor version. You could for example check the existing tags to find that out.

```
 git tag --list '0.X*'
```

## Create Release Branch

Create a release branch which is named `release-0.X.Y` based on `stable/0.X`.
Where `Y` is incremented by one to the previous release.

## Check CI

There are no code problems on the release branch ([check ci](https://ci.zeebe.camunda.cloud/job/zeebe-io/job/zeebe/))

## Run QA Protocol

Select Run with parameters in Jenkins for the release branch. Select RUN QA and enter the template generation for the QA run to use.

Hints:

- The template generation is used to set the version of Operate/Elasticsearch for the QA run. This must be a generation which already exists in Cloud on Int stage. It should also fit to the version you release (so if the next release is 0.24.2 the template generation probably is 0.24.1)
- Jenkins will be notified of the result of the tests. If any test fails, the Jenkins build fails and test reports are available in the Google Sheet and a message is posted to Slack. Both Slack and Google Sheet contain a link to the build that started the QA run.
- If the build gets stuck, have a look at Operate to see whether any incidents were raised. This is the one missing loophole, because Jenkins has no way of knowing when incidents were created


## Trigger Release

Steps:

- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Merge release into stable](#merge-release-to-stable)

#### Trigger the Release Build

Start the release pipeline of the Zeebe projects:
https://ci.zeebe.camunda.cloud/job/zeebe-release/

The parameters should be:

```
RELEASE_VERSION: 0.X.Y the version you want to release
DEVELOPMENT_VERSION: 0.X.Y-SNAPSHOT the next snapshot version
PUSH_CHANGES: true
PUSH_DOCKER: true
PUSH_DOCS: false for alpha releases or patch releases
IS_LATEST: only true for latest minor!
```

Click Build and wait for the pipeline to finish.

#### Test Release

Test the release.
Run the get started and the quick start guide:

 * https://github.com/zeebe-io/zeebe-get-started-java-client
 * https://github.com/zeebe-io/zeebe-get-started-go-client
 * https://docs.zeebe.io/introduction/quickstart.html

## Merge release to stable

If the release is done the changes should be merged to the related `stable` branch.

You can use the following commands:
```sh
git checkout release-0.X.Y
git pull origin release-0.X.Y

git checkout stable/0.X
git pull origin stable/0.X
git merge --no-ff release-0.X.Y
git push origin stable/0.X

git push origin :release-0.X.Y
```

## Maven Central Release

1. Go to [Maven Central](https://s01.oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Maven+Central+Release) under 'Maven Central Release'
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Zeebe staging repositories there.
4. Mark each repository you want to release, which should be one for zeebe and one for atomix.

    >io.zeebe:*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Github Release

If you haven't yet, download and install the [Zeebe Changelog tool](https://github.com/zeebe-io/zeebe-changelog), `zcl`. Additionally, you'll also need a Github 'Personal Access Token' that can be generated in [your Github's settings](https://github.com/settings/tokens). The token needs to have `public_repo` scope. For completeness, we will pass the token into `zcl` as a parameter but you can set it as an environment variable `GITHUB_TOKEN`.

Next, add the release labels to release's issues, specifying the previous and current release in place of `ZCL_FROM_REV` (the last minor/bug-fix version) and `ZCL_TARGET_REV` (the version that is released), respectively. `ZCL_FROM_REV` and `ZCL_FROM_REV` should be replaced with the tag name.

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

## Copy Operate Artifacts

We need to publish the operate artifacts again. Copy the artifacts from the related minor version and add them to the draft release.

## Publish Release

After the changelog is up to date and the operate resources are added, you can publish the release.
Notify the teams that there is a new patch version out.

