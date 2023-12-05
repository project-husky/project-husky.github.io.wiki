# Meeting Workgroup Husky (December 5th, 2023, 08:00-08:30 CET)

!!! DRAFT DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/owf-gdzq-rek)

## Presence:
* Roeland Luykx (RALY GmbH)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)
* Andreas Schuler (ELGA)
* Christian Fuchs (Sopra Steria)
* Claudiu Abrudan (Sopra Steria)
* Martin Smock (eHealth Suisse)

## Excused:
* Nikola Tanjga (ELGA)
* Anna Jungwirth (et-innovations)
* Tanja Reiterer (et-innovations)
* Oliver Egger (ahdis ag)

## Agenda
* New HUSKY API (Service)
* Dependency Updates
* Status/Work in Progress
* Varia
* Next Release
* Next Meeting

### New HUSKY API (Christian Fuchs)
* Presentation API / Service
* Code integration in a new branch to husky project (new maven module)
* Integrationtests to the integration project


### Dependency Updates (All, Diskussion)
* Java 17 ff
* Spring-Boot 3 - hapi fhir issues, autoconfiguration will be changed on spring-boot 3
* IPF - Spring - not yet ready due to hapi fhir issues (https://github.com/oehf/ipf/issues/414)
* Husky Issue https://github.com/project-husky/husky/issues/60


### Status/Work in Progress
What is actually in work?
* Integration Tests - Offene Punkte PPQ
* EMED: No status info. Invitation do daniel for participating in this meeting should be organized (RL)
* PDQ Transaktion ITI-47 bug fix (et-innovations) issue. Fixed.
* Mobile access gateway will be switched to the husky api. IPF update in husky (2024?)

Issues:
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (15 open)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (1 open)

### Varia
* Husky library is not thread safe. Soprasteria has a proposal.

### Next Release
* Date open. Depends on status of work. Possible end of November? 
* Check for release date of IPF (Dmytro) -> new release available

### Next Meeting
January 9th, 2024
