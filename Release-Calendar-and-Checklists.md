
Release Calendar
===

> Spring release calendar: https://spring-calendar.cfapps.io/

| Release | Scheduled Date | Dependencies | Status | 
|---|---|---|---|
| Spring Data Neo4j 5.0.0.M1 (Kay) | 18th Nov ’16 | Neo4j OGM 2.1.0.M1 | Released |
| Neo4j OGM 2.1.0.M01 | 21st Nov ’16 | Neo4j 2.3.8/3.0.7, Bolt 1.0.6 | Released |
| Neo4j OGM 2.1.0.RC1 | 25th Nov ’16 | Neo4j 2.3.8/3.0.7, Bolt 1.0.6 | Released |
| Spring Data Neo4j 4.2.0.RC1  (Ingalls) | 2nd Dec ’16 | Neo4j OGM 2.1.0.RC1 | Released |
| Neo4j 3.1.0 | 13th Dec ’16 | | Released |
| Spring Data Neo4j 4.1.6.RELEASE  (Hopper SR5) | 14th Dec ’16 | Neo4j OGM 2.0.6 | Released |
| Spring Boot 1.4.3.RELEASE | 15th Dec ’16 | Spring Data Neo4j 4.1.6.RELEASE | Released |
| Neo4j OGM 2.1.0 | 16th Dec ’16 |  Neo4J 2.3.8/3.0.7/3.1.0, Bolt 1.1.0 | Released |
| Spring Boot 1.5.0.RC1 | 21st Dec ’16 | Spring Data Neo4j 4.2.0.RELEASE | Released |
| Spring Data Neo4j 5.0.0.M2 (Kay) | 23rd Jan ’17 | Neo4j OGM 3.0.0.M1 | |
| Spring Data Neo4j 4.2.0.RELEASE (Ingalls) | 23rd Jan ’17 | Neo4j OGM 2.1.1  | |
| Spring Boot 1.5.0.RELEASE | 25th Jan ’17 | Spring Data Neo4j 4.2.0.RELEASE |  |
| Spring Data Neo4j 5.0.0.RC1 (Kay) | 20 Mar ’17 | Neo4j OGM 3.0.0.RC1 | |
| Spring Boot 2.0.0.M1 | 30th Mar ’17 | Spring Data Neo4j 5.0.0.RC1 |  |

Branching
===
All ticket’s should be done on branches:

- Ticket/Issue branch of the form of: 
    - `issue/DATAGRAPH-XXX`: For JIRA tickets.
    - `issue/<issue number>`: For Github Issues.
- If a JIRA or Github issue does not exist (e.g. for a new feature or enhancement), create one for that feature first.


Ticket Completion Checklist
===
1. [ ] Implement required functionality.
1. [ ] Unit tested.
1. [ ] Integration tested (if required).
1. [ ] Javadoc’ed
1. [ ] Code formatted to SDN/OGM standard. (https://github.com/spring-projects/spring-data-build/tree/master/etc/ide)
1. [ ] Reference documentation updated.
1. [ ] Change log updated.
1. [ ] Pull Request raised.
1. [ ] Code reviewed by another core developer.
1. [ ] Branch merged and deleted.
1. [ ] CI passes
1. [ ] Snapshot Build deployed
1. [ ] Ticket closed.

OGM Release Checklist
===
A more up to date version [here](https://github.com/neo4j/neo4j-ogm/wiki/Release-Checklist). Todo : check consistence of these lists
1. [ ] Verify `CHANGES.txt` has no missing entries (Check commit history).
1. [ ] Generate and review the reference documentation for content and consistency with the new changes being made.
1. [ ] Ensure the CI server successfully passes all builds: https://build.neohq.net. 
1. [ ] Email/Slack message the Neo4j Release Engineering Team (Lasse) requesting a release of the version specified in the change log.
1. [ ] Wait for the release artifacts to become available in Maven Central. The Neo4j Release Engineering Team will usually publish a message on Slack indicating availability. Verify the release is available here (Note: Search can sometimes take a while to update).
1. [ ] Bump the version in the `pom.xml` (e.g. from 2.1.0-SNAPSHOT to 2.1.1-SNAPSHOT). 
1. [ ] Email/Slack message the Neo4j Release Engineering Team (Lasse) requesting a new snapshot version be published.
1. [ ] Update downstream dependencies
  1. [ ] Update the Neo4j OGM University https://github.com/neo4j-examples/neo4j-ogm-university sample application on `master`, 'http' and `embedded` branches:
    1. [ ] update `build.gradle` with the newly released OGM version.
    1. [ ] Double check application runs without issues (manually hit the endpoints)
    1. [ ] Reread documentation to make sure it is consistent with incoming changes.
  1. [ ] For all relevant branches of SDN that the newly released OGM affects:
    1. [ ] Update the SDN sub-module `pom.xml`’s with the new version of OGM available in Maven Central.
    1. [ ] Verify build and tests pass and commit/push
    1. [ ] Verify the CI server successfully builds the branch: https://build.spring.io/browse/SPRINGDATA-DATAGRAPH/branches.


SDN Release Checklist
=== 
1. [ ] Ensure the OGM Release Checklist has been completed successfully.
1. [ ] Ensure all commits in SDN are of the form: `DATAGRAPH-XXX - brief message.`. See here for more details: https://github.com/spring-projects/spring-data-build/blob/master/CONTRIBUTING.adoc#quickstart.
1. [ ] Generate and review the reference documentation for content and consistency with the new changes being made. If required create a new JIRA and fix documentation.
1. [ ] Go to:  https://jira.spring.io/browse/DATAGRAPH and select the version we're releasing and make sure every issue has status = Closed (Resolved won't do, must be Closed).  There is no need to update the change log as Oliver will do this as part of the release process.
1. [ ] Go to:  https://jira.spring.io/browse/DATAGRAPH and create a task:  "Update OGM to version XXX”.  At this stage this is the only issue that should remain open.
1. [ ] Update the copyright date if necessary in `src/main/asciidoc/index.doc` and commit/push.
1. [ ] Update the OGM version in `spring-data-neo4j/pom.xml` (the `<neo4j.ogm.version>` property) to the current OGM release if it hasn’t already been done so and commit/push. *This must be a stable release. No Snapshots!*
1. [ ] Verify the correct version of Spring Data Commons is being used.
1. [ ] Go to:  https://build.spring.io/browse/SPRINGDATA-DATAGRAPH and ensure the build passes.
1. [ ] At this stage update downstream dependencies.
1. [ ] Update downstream dependencies
  1. [ ] Mark a ticket in Spring Boot to upgrade their next minor/path release with the new version: https://github.com/spring-projects/spring-boot/issues.
  1. [ ] Update the SDN University https://github.com/neo4j-examples/sdn4-university sample application on `master` (or branch if new major version).
  1. [ ] Update the SDN Movies https://github.com/neo4j-examples/movies-java-spring-data-neo4j-4 sample application on `master`
  1. [ ] Update Spring Data Examples https://github.com/spring-projects/spring-data-examples sample application on `master`.
  1. [ ] Verify and if required, update the Spring Data Neo4j Homepage (http://projects.spring.io/spring-data-neo4j). To do this you will need to use branch: https://github.com/spring-projects/spring-data-neo4j/tree/gh-pages
  1. [ ] Verify and update the Spring Getting Started Guide (https://spring.io/guides/gs/accessing-data-neo4j/). To do this https://github.com/spring-guides/gs-accessing-data-neo4j
  1. [ ] Verify and update the Spring Accessing Neo4j with REST Guide (https://spring.io/guides/gs/accessing-neo4j-data-rest/). To do this https://github.com/spring-guides/gs-accessing-neo4j-data-rest
  1. [ ] Verify and update the SDN Cineasts (https://github.com/neo4j-examples/sdn4-cineasts) sample project on `master`.
1. [ ] Notify Oliver that SDN is ready to be released via email/skype.
1. [ ] Verify after 24 hours that the Spring Data build process has updated all the versions in `spring-data-neo4j/pom.xml`.
1. [ ] Raise a JIRA and Update `spring-data-neo4j/pom.xml` to the latest snapshot release to continue commits on master.
1. [ ] Update the [issue templates](https://github.com/neo4j-examples/neo4j-sdn-ogm-issue-report-template)




