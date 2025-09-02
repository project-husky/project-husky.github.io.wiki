# Meeting Workgroup Husky (September 2nd, 2025, 08:30-09:00 CET/CEST)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/ivp-yish-qwc)

## Presence:
* Roeland Luykx (RALY GmbH)
* Daniel VAZQUEZ RIVERA (HUG)
* Carole Kaiser (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (ahdis ag)

## Excused/Not available:

* Oliver Egger (ahdis)
* Andreas Schuler (ELGA)
* Tanja Reiterer (et-innovations)


## Agenda
* Status/Work in Progress
* Next Release
* Projectathon
* Varia
* Next Meeting

### Status/Work in Progress
#### Release
* latest release v[3.1.0](https://github.com/project-husky/husky/releases/tag/husky-api-3.1.0) - published Mai 13th, 2025
* latest release v[2.5.3](https://github.com/project-husky/husky/releases/tag/husky-api-2.5.3) - published Mai 13th, 2025

#### Issues:
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (13 open, 4 bug, 6 enhancement, 3 maintenance)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (3 open)

#### IPF:
* Releases 5.1.0 is published end of august 26th, 2025.

#### What is actually in work?
* Migration to IPF 5.1.0 including spring-boot 3.5.5.
* Integration Project is failing due to changes in test environment - missing referencing document. Has to be fixed with special SIM on reference environment.
* CH-VACD is aligned with latest ballot version of CH-VACD. Implemented and Merged.
* Implememtation of the [PMLC conversion to eMediplan CHMED16A](https://github.com/project-husky/husky/issues/262)
* Implementation of the [CH-EMED-EPR - PML](https://github.com/project-husky/husky/issues/273)

### Next Release
* Release 3.2.0 Friday Sep 5th, 2025: IPF 5.1.0, CH-VACD and other fixes.

### Projectathon
* The ch-vacd implementation will be tested by RALY GmbH
* The HUSKY Communication (IHE profiles) will be used in a implementation by RALY GmbH
* VaccinationModul with focus on the format, updated to last version of HUSKY
* HUG tests ch-emed.

### Varia
* Carole: [i14y platform](https://www.i14y.admin.ch/en/catalog/datasets/EPD_Metadaten/datastructure) with API. Based on the version 202406. Mapping for DocumentEntry.classCode_DocumentEntry.typeCode_mapping und HCProfessional.hcProfessionSpecialisationMap is missing, not yet possible to set in i14y platform. more information see:
* * Tutorial für Nutzung API: [I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials)
* * Swagger Public API: [I14Y Console Public](https://apiconsole.i14y.admin.ch/public/v1/index.html)
* * Public API Dokumentation: [tutorials/content/Public API's documentation.ipynb at main · I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials/blob/main/content/Public%20API's%20documentation.ipynb)
* eHealth Suisse tries to priorize the transactions for a PIS to have some roadmap about the project in the future.

### Next Meeting
* Oktober 7th, 2025, 08:30 CEST