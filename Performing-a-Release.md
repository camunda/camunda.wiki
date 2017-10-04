# Release Procedure

Steps:
- [ ] Set a calendar appointment (regular it is the 1st tuesday of the month)
- [ ] [Check Preconditions](#check-preconditions)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Test Release](#test-release)
- [ ] [Fill Out GitHub release page](#github-release)
- [ ] [Update the getting started guide](#get-started)
- [ ] [Inform everyone](#inform-everyone)
- [ ] Ask marketing for social media notifications
- [ ] [Celebrate the release](#celebrate-the-release)
- [ ] [Archive Done Column in Waffle](#archive-done-column-in-waffle)
- [ ] [Choose the next release manager](#choose-the-next-release-manager)

## Check Preconditions

- There are no code problems ([check ci](https://hq2.camunda.com/jenkins/zeebe/))
- There are no open code tickets. If there are tickets left, ask the assigned people to finish them or postpone them to the next release.
- Send an email to the team:
```
Hey team,

Please stop pushing to master since we are going to build the next release. I’ll let you know once the release is done.

Thank you!
```

## Trigger the Release Build

Check if any dependency of https://github.com/camunda-tngp/zeebe (including transitive) needs to be built first:

* zb-build-tools
* zb-parent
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

Test the release. If you are satisfied with the release, send an email to the team:

```
Hey,

the release is built successfully and all test are passed, you can commit to master again.

```

## Github Release

Adjust description to contain the changelog of the release on GitHub: https://github.com/zeebe-io/zeebe/releases

## Get Started

If any client API (Go or Java) has changed, we need to ensure that the getting started guides still work with the new release. This task can be delegated to people who know what needs to be checked and done.

## Inform everyone

When the release is out, send out an email to alle@camunda.com:

```
Hi all,

Zeebe has been released just now. The new features are

* ...
* ...

How to try it:

* Java Getting Started Guide: https://docs.zeebe.io/java-client/get-started.html

...

Stay tuned!
```

## Archive Done Column in Waffle

Archive all tickets which are in the Done column of the [waffle board](https://waffle.io/camunda-tngp/tasks).

## Celebrate the Release

Make an appointment for the team at 'In Front of the TV' at 4/5pm to drink a beer. Talk about new features and the next steps.

Before you treat your colleagues to a beer, check the level of the fridge (at least two hours beforehand)!

## Choose the next Release Manager

Should be choosen by round-robin of the candidate list:

* Philipp
* Thorben
* Christopher
* Sebastian
* Sam
