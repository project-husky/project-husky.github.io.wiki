# Meeting Workgroup Husky (July 4th, 2023, 08:00-08:30 CET)

## Access:
[Google Meet](https://meet.google.com/owf-gdzq-rek)

## Presence:
* Roeland Luykx (RALY GmbH)
* Tanja Reiterer (et-innovations)
* Anna Jungwirth (et-innovations)
* Oliver Egger (ahdis ag)
* Nikola Tanjga (ELGA)
* Martin Smock (eHealth Suisse)
* Dmytro Rud (IPF Developer, adesso)
* Quentin Ligier (HUG/ahdis ag)

## Excused:
* Carole Kaiser (eHealth Suisse)


## Agenda
* Source Code Repo / Processes
* Work in Progress
* API Refactoring
* Varia

## Discussion
### Source Code Repo / Processes
During last meeting, nikola proposed to have a look at the elga terminologit informations:
[Contributing](https://gitlab.com/elga-gmbh/termgit-dev/-/blob/dev/CONTRIBUTING.md)
[Code of conduct](https://gitlab.com/elga-gmbh/termgit-dev/-/blob/dev/CODE_OF_CONDUCT.md)

Based on some point out of the above links, the proposal of the process would be:
* It is planned to protect the master branch. This branch should be used for building releases.
* A new branch called "develop" should be introduced. This branch will also be protected and PR's can only be merged by people making reviews of the changes. should not be the same as developer.
* Contributing to the source code should always start with adding an issue with clear understandable requirements or bug descriptions.
* Create your own branch from the current development branch with a name including the issue number.
* Once you will be finished, you can make a Pull Request (PR) with a speaking merge title and the link to the issue.
* Assign one or more reviewer
* Once all reviews are done and ok, the PR will be merged



### Work in Progress
What is actually in work?
* Fix of integration tests
* Fix of certificates for reference environment
*

Issues:
* [Husky Api Issues](https://github.com/project-husky/husky-integration-tests/issues) (12 open)
* [Integration Issues](https://github.com/project-husky/husky-integration-tests/issues) (3 open)


### API Refactoring
* Status?

### Varia
* 


