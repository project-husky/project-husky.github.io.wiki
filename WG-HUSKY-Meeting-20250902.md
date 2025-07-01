# Meeting Workgroup Husky (September 2nd, 2025, 08:30-09:00 CET/CEST)

!!! DRAFT !!!

## Access:
[Google Meet](https://meet.google.com/ivp-yish-qwc)

## Presence:
* Roeland Luykx (RALY GmbH)
* Daniel VAZQUEZ RIVERA (HUG)
* Carole Kaiser (eHealth Suisse)
* Quentin Ligier (ahdis ag)
* Dmytro Rud (IPF Developer, adesso)
* Tanja Reiterer (et-innovations)
* Oliver Egger (ahdis)
* Andreas Schuler (ELGA)

## Excused/Not available:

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
* [Husky Api Issues](https://github.com/project-husky/husky/issues) (11 open, 4 bug, 5 enhancement, 2 maintenance)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (2 open)

#### IPF:
* Status, Releases 5.1 will be released in next days.

#### What is actually in work?
* Integration Project is failing due to changes in test environment - missing refencing document. Has to be fixed with special SIM on reference environment.
* Austria updating to version 3. then more extensions for austria (vaccinations). still fixing bugs.
* CH-VACD is aligned with latest branch and ongoing. 
* New version of SNOMED CT Swiss Edition begin of june, 7th 2025 -> [updates of the valuesets](https://github.com/project-husky/husky/issues/261)??
* Implememtation of the [PMLC conversion to eMediplan CHMED16A](https://github.com/project-husky/husky/issues/262)

### Next Release
* release 3.2.0 with changes in valuesets if there are and update to IPF 5.1. end of july?

### Projectathon
* The ch-vacd implementation will be tested by RALY GmbH
* The HUSKY Communication (IHE profiles) will be used in a implementation by RALY GmbH
* VaccinationModul with focus on the format.
* HUG tests ch-emed.

### Varia
* Formatting is still open
* Carole: [i14y platform](https://www.i14y.admin.ch/en/catalog/datasets/EPD_Metadaten/datastructure) with API. Based on the version 202406. Mapping for DocumentEntry.classCode_DocumentEntry.typeCode_mapping und HCProfessional.hcProfessionSpecialisationMap is missing, not yet possible to set in i14y platform. more information see:
* * Tutorial für Nutzung API: [I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials)
* * Swagger Public API: [I14Y Console Public](https://apiconsole.i14y.admin.ch/public/v1/index.html)
* * Public API Dokumentation: [tutorials/content/Public API's documentation.ipynb at main · I14Y-ch/tutorials](https://github.com/I14Y-ch/tutorials/blob/main/content/Public%20API's%20documentation.ipynb)
* eHealth Suisse is tries to priorize the transactions for a PIS to have some roadmap about the project in the future.

### Next Meeting
* Oktober 7th, 2025