# Meeting Workgroup Husky (September 3rd, 2024, 08:00-08:30 CET)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/owf-gdzq-rek)

## Presence:
* Roeland Luykx (RALY GmbH)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)
* Oliver Egger (ahdis)
* Christian Fuchs (Sopra Steria)
* Claudiu Abrudan (Sopra Steria)
* Daniel VAZQUEZ RIVERA (HUG) 
* Andreas Schuler (ELGA)
* Tanja Reiterer (et-innovations)


## Excused/Not available:


## Agenda
* Dev Procedure
* Status/Work in Progress
* Varia
* Next Release
* Next Meeting

### Dev procedure
* open issue
* claim issue 
* create branch from out of issue on github
* work on the branch, make commits and pushes
* after finishing and testing create a PR branch -> develop
* define one or two reviewer(s) 
* wait for review and react
the PR will be merged (if reviewed and ok with the running tests) on the moment a next release will be done (perhaps together with other PR's.
the HUSKY projectmanager (Roeland) will do this.


### Status/Work in Progress
Release
* latest release v[2.5.2](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.2) ( Sep 2nd, 2024)
* v[2.5.1](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.1) ( Aug th, 2024)
* v[2.5.0](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.0) ( Jul 5th, 2024)

Issues:
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (15 open)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (1 open)

What is actually in work?

* [PR Update enum from value sets in eMed](https://github.com/project-husky/husky/pull/137)

* [PR Fix initialization of eMed sections in Compositions](https://github.com/project-husky/husky/pull/136)

* Integration Tests Release not yet done due to failing valueset tests. (Hint User Agent missing)

* [Code Formatting](https://github.com/project-husky/husky/issues/132): During migration of the project from ehealtConnector the documentation about the codestyle and codeformat is missing. The configuration of the codeformat and codecleanup (eclipse and maven plugin formatting) where removed! The formatting is still the same, because there was never a discussion about it. The main issue is the **_tab_** versus **_space_**. according to the formatting until now its **_tab_** with the equivalent of **_4 spaces_**. As PL, I will check for other possibilities - like maven plugin for formatting. Proposals are prettier-java and google-java-format. The requirements:
  * Usable in different IDE's (Eclipse, IntelliJ, VSC...)
  * Formatting on save
  * Formatting and validation by maven

* [Updates according to new dependency](https://github.com/project-husky/husky/issues/60) versions like HAPI FHIR, IPF, Spring-Boot ([Branch](https://github.com/project-husky/husky/tree/60-future-dependency-upgrades)).
  * HAPI FHIR 7.x should be ready
  * spring-boot 3.2.x
  * IPF 5.0-m1 (Is there still the [issue](https://issues.apache.org/jira/browse/CXF-8671)?
  * Will end in release 3.0.0 due to major changes in dependent frameworks
  * Timeline for Release? Depends on IPF/CXF - no date available.

* Missing ValueSet Releases
  * Last 2 releases are missing
  * Next release yaml should be prepared



### Varia
* TraceId for audit logs in work.


### Next Release
* release 2.5.x on bug fixes...

### Next Meeting
Oktober 1st, 2024