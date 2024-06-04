# Meeting Workgroup Husky (September 6th, 2022, 08:00-09:00)

## Access:
[Google Meet](https://meet.google.com/cpd-kuzu-rgs)

## Presence:
* Carole Kaiser (eHealth Suisse)
* Nikola Tanjga (ELGA)
* Oliver Egger (ahdis ag)
* Dmytro Rud (IPF Developer, adesso)
* Roeland Luykx (RALY GmbH)
* Tanja Reiterer (et-innovations)
* Quentin Ligier (HUG)
* Martin Smock (eHealth Suisse)

Excused:
* Anna Jungwirth (et-innovations)
* Christoph Knöpfel (IHE Suisse)


## Agenda
* Maven repo
* HUSKY Release
* Problems Eclipse/IntelliJ IDE's
* Issues
* Info interoperability-award-2022

## Diskussion

### Maven Repository
* Is there somebody who can offer a maven repo service?
* Official Maven Central has some requirement: 
  [Guide to uploading artifacts to the Central Repository](https://maven.apache.org/repository/guide-central-repository-upload.html)

et-innovations will look internally. 
RL will look with IHE Suisse for the domain.

### HUSKY Release
* Release can be build as soon as we have a maven repo.

Release Date: When should be a release available. 
* eHealthSuisse/Impfmodul should have a release until beginning of november 2022
* AT needs also a release for their CDA stuff. november / end of year would be good.


### Problems Eclipse/IntelliJ IDE's
* In the IDE's we have some problems with the project as of java version >9. multiple package definitions on dependencies
* Problem is solved with exclusions of packages defining same namespaces.

Please follow the [development guidelines](https://github.com/project-husky/husky/blob/master/docs/Development.md) to avoid some problems in the future.

### Issues
[Issue List](https://github.com/project-husky/husky/issues)

### Interoperability-award-2022
* HUSKY is one of the 13 chosen projects, voting until 30.09.2022!
[Vote!](https://www.x-ehealth.eu/interoperability-award-2022/)
