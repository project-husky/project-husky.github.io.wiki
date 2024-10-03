# Meeting Workgroup Husky (Oktober 3rd, 2024, 08:00-08:30 CET)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/owf-gdzq-rek)

## Presence:
* Roeland Luykx (RALY GmbH)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)
* Daniel VAZQUEZ RIVERA (HUG) 

## Excused/Not available:
* Oliver Egger (ahdis)
* Christian Fuchs (Sopra Steria)
* Claudiu Abrudan (Sopra Steria)
* Andreas Schuler (ELGA)
* Tanja Reiterer (et-innovations)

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

### Formatting
* is still open, sorry

### Status/Work in Progress
Release
* latest release v[2.5.2](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.2) ( Sep 2nd, 2024)
* v[2.5.1](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.1) ( Aug th, 2024)
* v[2.5.0](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.0) ( Jul 5th, 2024)

Issues:
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (21 open, 5 bug, 11 enhancement, 2 maintenance, 2 question, 1 backlog)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (1 open)

What is actually in work?

* Integration Tests Release not yet done due to failing valueset tests. (Hint User Agent missing)

* [Updates according to new dependency](https://github.com/project-husky/husky/issues/60) versions like HAPI FHIR, IPF, Spring-Boot ([Branch](https://github.com/project-husky/husky/tree/60-future-dependency-upgrades)).
  * HAPI FHIR 7.x should be ready
  * spring-boot 3.2.x
  * IPF 5.0-m3 <a href="https://github.com/oehf/ipf/issues/414" target="_blank">Upgrade Issue</a> (The [issue](https://issues.apache.org/jira/browse/CXF-8671) --> solved in [4.1.0](https://issues.apache.org/jira/issues/?jql=project+%3D+CXF+AND+fixVersion+%3D+4.1.0) is still in progress. only affects async communitcation.)  
  * Will end in release 3.0.0 due to major changes in dependent frameworks
  * Timeline for Release? Depends on IPF/CXF - no date available.
  * TraceId for audit logs since 5.0-m2.
  Timeline IPF Release 5 not yet fixed.
  Lets go for an update with 5.0-m3 to check the issues in HUSKY and solve them for a release 3.0.0. Date: ASAP

* [CH VACD & CH CORE Implementation](https://github.com/project-husky/husky/issues/162)

* [XUA SimpleClient Encoding Problem on multiparted](https://github.com/project-husky/husky/issues/171)

* SNAPSHOT Repository problems should somehow solved.

* Hands On Projects
  * [CH EMED](https://github.com/project-husky/husky-handson-emed)
  * [CH VACD](https://github.com/project-husky/husky-handson-vacd)

### Next Release
* release 2.5.3 on bug fixes (with [issue](https://github.com/project-husky/husky/issues/178))

### Varia
* Work open on the Service API for complete and correct functions of husky (projectathon issues ...)

### Next Meeting
November 5th, 2024