# Meeting Workgroup Husky (October 7th, 2025, 08:30-09:00 CET/CEST)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/ivp-yish-qwc)

## Presence:
* Roeland Luykx (RALY GmbH)
* Daniel VAZQUEZ RIVERA (HUG)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)
* Tanja Reiterer (et-innovations)

## Excused/Not available:
* Oliver Egger (ahdis)
* Andreas Schuler (ELGA)

## Agenda
* Status/Work in Progress
* Next Release
* Projectathon
* Varia
* Next Meeting

### Status/Work in Progress
#### Release
* latest release v[3.2.0](https://github.com/project-husky/husky/releases/tag/husky-api-3.2.0) - published Oktober 3rd, 2025
* latest release v[2.5.3](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.3) - published Mai 13th, 2025

#### Issues:
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (13 open, 4 bug, 7 enhancement, 2 maintenance)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (3 open)

#### What is actually in work?
* Open [check-issue-done](https://github.com/project-husky/husky/issues?q=is%3Aissue%20state%3Aopen%20label%3Acheck-issue-done) with not clear state
* Integration Project is failing due to changes in test environment - missing referencing document. Has to be fixed with special SIM on reference environment.
* Extend functions of HUSKY service - additional xds stored queries, RMU, XDSi [Issue 294](https://github.com/project-husky/husky/issues/294)
* Work on eMediplan PDF creation [#292](https://github.com/project-husky/husky/issues/292) 

### Next Release
* Release 3.3.0 with extended HUSKY service. Date open.

### Projectathon
* The ch-vacd implementation tested and fixed (RALY GmbH)
* VaccinationModul with focus on the format, updated to last version of HUSKY?
* The ch-emed implementation tested and fixed (HUG)


### Varia
* Carole: [i14y platform](https://www.i14y.admin.ch/en/catalog/datasets/EPD_Metadaten/datastructure) with API. Based on the version 202406. Mapping for DocumentEntry.classCode_DocumentEntry.typeCode_mapping und HCProfessional.hcProfessionSpecialisationMap is missing, not yet possible to set in i14y platform. more information see:
* * Tutorial für Nutzung API: [I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials)
* * Swagger Public API: [I14Y Console Public](https://apiconsole.i14y.admin.ch/public/v1/index.html)
* * Public API Dokumentation: [tutorials/content/Public API's documentation.ipynb at main · I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials/blob/main/content/Public%20API's%20documentation.ipynb)
* eHealth Suisse tries to priorize the transactions for a PIS to have some roadmap about the project in the future.

### Next Meeting
* November 4th, 2025, 08:30 CEST