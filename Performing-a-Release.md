# Release Procedure

Steps:
- [ ] [Set a calendar appointment](#set-a-calendar-appointment)
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Fill Out GitHub release page](#github-release)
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
- Send an email or slack message to the team:
```
Hey team,

Please stop pushing to master since we are going to build the next release. I’ll let you know once the release is done.

Thank you!
```

## Trigger the Release Build

Check if any dependency of https://github.com/camunda-tngp/zeebe (including transitive) needs to be built first:

* zb-build-tools
* zb-parent
* zb-bom
* zb-util
* zb-service-container
* zb-msgpack-json-path
* zb-dispatcher
* zb-transport
* zb-logstreams
* zb-protocol
* zb-raft
* zeebe

If in doubt, check the POMs in zeebe for SNAPSHOT dependencies.

For any such project, [build the release](https://hq2.camunda.com/jenkins/zeebe/view/Distro-Jobs/) and adjust the version in the depending projects.

Open the following URL of Jenkins:

https://hq2.camunda.com/jenkins/zeebe/view/Distro-Jobs/job/zeebe-DISTRO-maven-deploy/

Click on the "Build with Parameters" icon. Make sure to set the configuration to something like:

```
DEVELOPMENT_VERSION: 1.0.0-SNAPSHOT
RELEASE_VERSION:     1.0.0-alpha2
```

Click Build and wait for the following job to finish.

Build the Go client (TODO: details how to do that)

## Test Release

Test the release. If you are satisfied with the release, send an email or a slack message to the team:

```
Hey,

the release is built successfully and all test are passed, you can commit to master again.

```

## Github Release

Adjust description to contain the changelog of the release on GitHub: https://github.com/zeebe-io/zeebe/releases

## Get Started

If any client API (Go or Java) has changed, we need to ensure that the getting started guides still work with the new release. This task can be delegated to people who know what needs to be checked and done.

## Write Release Announcement 

Ask team members about what features the new release include and write a release announcement which contains new features. If new community projects emerge or are release with new features mention them too.

```
Hi all,

Zeebe version X.X.X has been released just now. The new features are

- Description of the feature: If possible include link to docs

How to try it:

- Command Line Interface: https://github.com/zeebe-io/zbc-go#usage
- Java Getting Started Guide: https://docs.zeebe.io/java-client/get-started.html
- Go Client: https://godoc.org/github.com/zeebe-io/zbc-go/zbc

Stay tuned!
```

## Heads up for marketing social media notifications

Give a heads up to marketing so they can prepare the release notification. Send an email to Darya with the release announcement, so she can use this for marketing notifications.

## Inform everyone

When the release is out, send out an email to alle@camunda.com with the release announcement. Post the announcement also to the Zeebe forum announcements category: https://forum.zeebe.io/c/announcements

## Celebrate the Release

Make an appointment for the team at 'In Front of the TV' at 4/5pm to drink a beer. Talk about new features and the next steps.

Before you treat your colleagues to a beer, check the level of the fridge (at least two hours beforehand)!

## Choose the next Release Manager

Should be chosen by round-robin of the candidate list and announced in the slack channel or the daily:

* Philipp
* Thorben
* Christopher
* Sebastian
* Sam
