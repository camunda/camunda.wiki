# Release Procedure

Steps:
- [ ] [Set a calendar appointment](#set-a-calendar-appointment)
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Maven Central Release](#maven-central-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Adjust Docker Hub description](#docker-hub-description)
- [ ] [Update the getting started guide](#get-started)
- [ ] [Write Release Announcement](#write-release-announcement)
- [ ] [Heads up for marketing social media notifications](#heads-up-for-marketing-social-media-notifications)
- [ ] [Inform everyone](#inform-everyone)
- [ ] [Celebrate the release](#celebrate-the-release)
- [ ] [Archive Done Column in Waffle](#archive-done-column-in-waffle)
- [ ] [Choose the next release manager](#choose-the-next-release-manager)

## Set a calendar appointment

Zeebe is regularly release on the 1st Tuesday of the month. If this day is a holiday choose the next work day. Send a calendar appointment for the release to zeebe@camunda.com so the whole team is aware of the release date.

## Check Preconditions

- There are no code problems ([check ci](https://hq2.camunda.com/jenkins/zeebe/))
- There are no open code tickets. If there are tickets left, ask the assigned people to finish them or postpone them to the next release.
- The zbc Go client is merged to master and the [tests on master are green](https://travis-ci.org/zeebe-io/zbc-go/branches)
- Send an email or slack message to the team:
```
Hey team,

Please stop pushing to master since we are going to build the next release. I’ll let you know once the release is done.

Thank you!
```

## Trigger the Release Build

Check if [zb-parent](https://github.com/zeebe-io/zb-parent/commits/master) as to be released.
If so release [zb-parent](https://hq2.camunda.com/jenkins/zeebe/view/Distro-Jobs/job/zb-parent-DISTRO-maven-deploy/release/)
and update the `zb-parent` version in all project `pom.xml` files.

Start the release pipeline of the Zeebe projects:
https://hq2.camunda.com/jenkins/zeebe/view/Release/job/zeebe-RELEASE-pipeline/build?delay=0sec

The parameters should be:

```
BRANCH: master or a branch if you want to build a patch release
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

Test the release. If you are satisfied with the release, send an email or a slack message to the team:

```
Hey,

the release is built successfully and all test are passed, you can commit to master again.

```

## Maven Central Release

1. Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts) under 'Maven Central Release'
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Zeebe staging repositories there.
4. Mark each repository you want to release.

    >io.zeebe:*

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Github Release

Adjust description to contain the changelog of the release on GitHub:

- https://github.com/zeebe-io/zeebe/releases
- https://github.com/zeebe-io/zbctl/releases

## Docker Hub Description

Adjust description to contain the latest version of zeebe: https://hub.docker.com/r/camunda/zeebe/

If you don't have an account on docker hub ask someone who can do this, like Sebastian or Sam.

## Get Started

If any client API (Go or Java) has changed, we need to ensure that the getting started guides still work with the new release. This task can be delegated to people who know what needs to be checked and done.

## Write Release Announcement

Ask team members about what features the new release include and write a release announcement which contains new features. If new community projects emerge or are release with new features mention them too.

```
Hi all,

Zeebe version X.X.X has been released just now. The new features are

- Description of the feature: If possible include link to docs

Changelogs:

- https://github.com/zeebe-io/zeebe/releases/tag/X.X.X
- https://github.com/zeebe-io/zbctl/releases/tag/X.X.X

How to try it:

- Quickstart Guide: https://docs.zeebe.io/introduction/quickstart.html
- Java Getting Started Guide: https://docs.zeebe.io/java-client/get-started.html
- Go Getting Started Guide: https://docs.zeebe.io/go-client/get-started.html
- Command Line Interface: https://github.com/zeebe-io/zbctl

Stay tuned!
```

## Heads up for marketing social media notifications

Give a heads up to marketing so they can prepare the release notification. Send an email to Darya with the release announcement, so she can use this for marketing notifications.

## Inform everyone

When the release is out, send out an email to alle@camunda.com with the release announcement. Post the announcement also to the Zeebe forum announcements category: https://forum.zeebe.io/c/announcements

## Celebrate the Release

Make an appointment for the team at 'In Front of the TV' at 4/5pm to have a beverage of their choice. Talk about new features and the next steps.

## Choose the next Release Manager

Should be chosen by round-robin of the candidate list and announced in the slack channel or the daily:

* Philipp
* Thorben
* Christopher
* Sebastian
* Nicolas
* Sam
