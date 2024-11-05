# Meeting Workgroup Husky (November 5th, 2024, 08:00-08:30 CET)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/owf-gdzq-rek)

## Presence:
* Roeland Luykx (RALY GmbH)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)
* Daniel VAZQUEZ RIVERA (HUG) 
* Oliver Egger (ahdis)
* Christian Fuchs (Sopra Steria)
* Claudiu Abrudan (Sopra Steria)
* Andreas Schuler (ELGA)
* Tanja Reiterer (et-innovations)

## Excused/Not available:


## Agenda
* Status/Work in Progress
* Varia
* Next Release
* Next Meeting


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
  * There was a solution to update all dependencies and switching to java 21 and especially the switch from javax to jakarta.
  * The publishing process failed due to vulnerabilities and rejections by the central system. work has to be completed.
  * The gain will be to solve as much as possible vulneribilites to be able to publish.

* SNAPSHOT Repository problems should somehow be solved. Perhaps we can use github packages.

* Hands On Projects
  * [CH EMED](https://github.com/project-husky/husky-handson-emed)
  * [CH VACD](https://github.com/project-husky/husky-handson-vacd)

### Next Release
* release 2.5.3 on bug fixes (with [issue](https://github.com/project-husky/husky/issues/178))

### Varia
* Work open on the Service API for complete and correct functions of husky (projectathon issues ...)
* Formatting is still open, sorry

### Next Meeting
December 3rd, 2024