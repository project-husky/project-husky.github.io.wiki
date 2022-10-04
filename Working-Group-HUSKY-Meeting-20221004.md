# Meeting Workgroup Husky (Oktober 4th, 2022, 08:00-09:00)

## Access:
[Google Meet](https://meet.google.com/cpd-kuzu-rgs)

## Presence:
* Carole Kaiser (eHealth Suisse)
* Nikola Tanjga (ELGA)
* Oliver Egger (ahdis ag)
* Dmytro Rud (IPF Developer, adesso)
* Roeland Luykx (RALY GmbH)
* Quentin Ligier (HUG)
* Anna Jungwirth (et-innovations)
* Tanja Reiterer (et-innovations)

## Excused:
* Christoph Knöpfel (IHE Suisse)
* Martin Smock (eHealth Suisse)


## Agenda
* Maven Repository
* Change of package names
* How To Do
* Info interoperability-award-2022
* Integration Tests
* Issues

## Discussion

### Maven Repository (et-innovations)
Work is in progress to set up the repository. Is not yet ready to use. archiva.et-innovations.org
It should be finished by end of week 40.


### Change of package names

Today we have **org.husky** as package base. The corresponding internet domain husky.org is **NOT** free and available. To be able to put our jar's on maven central, we need to have a domain owning by IHE Suisse. We where able to register **projecthusky.org**.
Therefor we have to **migrate** our packages from org.husky to org.projecthusky.
This has to be done before we make the first release.

### How To Do
A reworked how to do (build, develop, ...) is available under [Installation.md](https://github.com/project-husky/husky/blob/doc/48-new-howtodo/docs/Installation.md)

### Info interoperability-award-2022
Public voting is closed. The winner will be announced at [2nd X-eHealth Innovation Day](https://www.x-ehealth.eu/2nd-xehealth-innovation-day/) on October 26th, 2022.

### Integration Tests
Moving integration tests to a separate project to avoid problems with building and availability of external resources (i.e. endpoints)

### Issues
[Issue overview](https://github.com/project-husky/husky/issues)

## Varia
* eHS is planning a contribution for rework of the convenience API. Idea: more unique pattern over all transactions/modules
* During IHE Connectathon in Montreux we had contact with people from France, Canada and the Netherlands with interest in the project. But until now there was no further contact.
