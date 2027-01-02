## ADDED Requirements

### Requirement: A contract family has one official home

openXmesh SHALL hold a contract family from openXfactory only under that repository's approved move
rules. **The owner** is the owner that those rules name. The move **lands** when openXfactory selects an
openXmesh version that holds the family and marks the family as relocating. Until then openXfactory SHALL
be the official home, and the manifest and the README of the spec leg SHALL say so.

The manifest SHALL record the source commit and digest of each file of the family. Until the move lands,
each file SHALL equal its source at that commit, except for the restatements that the approved file list
gives as exact old and new lines. A contract, a schema or an example SHALL NOT have a restatement. A
change to a recorded commit or digest SHALL need the review of the code owner.

After the move lands, the family's files SHALL be edited only in openXmesh. This SHALL NOT give
openXmesh a right to approve, dispatch or operate anything, or to change what a domain factory selects.

#### Scenario: Someone improves the copy too early
- **WHEN** a pull request changes a schema before the move lands and keeps its digest in the manifest
- **THEN** the check refuses the pull request and names the file

#### Scenario: A fix is copied again
- **WHEN** openXfactory fixes a file before the move lands, and a pull request here takes the fixed file with its new commit and digest
- **THEN** the check accepts it

#### Scenario: The move is given up
- **WHEN** the owner stops the move before it lands
- **THEN** openXmesh removes its copy, and openXfactory stays the only home

### Requirement: A held family is protected in every repository

In each openXmesh repository that holds or selects files of a family, a code owners file SHALL name the
owner for those files, for the workflows and for itself. The review of a code owner SHALL be required.
This SHALL be in place before the repository gets its first file of a family. Before the move lands, a
check that runs the family's checker SHALL be required for every merge.

#### Scenario: A schema is changed
- **WHEN** a pull request changes a schema of the family
- **THEN** the rules of the repository require the code owner's review and a passing check

#### Scenario: The protection itself is changed
- **WHEN** a pull request removes the family's rows from the code owners file
- **THEN** it needs the review of the code owner named there before the change

### Requirement: The checker runs with openXmesh's own files

The family's checker SHALL run with the files of the two openXmesh legs and nothing else. It SHALL NOT
need a checkout of openXfactory or of another component. Until the move lands, its output and exit code
SHALL equal those of openXfactory's checker on the same files, apart from folder names.

A check in one leg SHALL name the exact commit of the other leg that it uses. A leg, a file or a tool
that is missing SHALL make the check fail. It SHALL NOT be skipped.

#### Scenario: The other leg cannot be read
- **WHEN** the check in the spec leg cannot fetch the named commit of the code leg
- **THEN** the check fails and names that commit

#### Scenario: A note disappears
- **WHEN** the checker passes here but no longer prints a line that it prints in openXfactory
- **THEN** the copy is not offered to openXfactory until the reason is found

### Requirement: Shared files are registered copies

openXmesh MAY keep a copy of a shared openXfactory file that a held family needs. The manifest in the
spec leg SHALL list each copy with its path, its digest, the family that needs it and the openXfactory
release that it comes from. That release SHALL list the same content. The manifest SHALL list the copy as
used here and not owned here. All copies SHALL come from one release. A check SHALL refuse a copy that
differs from its digest, that is not listed, or that no held family needs.

#### Scenario: A shared file is edited here
- **WHEN** a pull request changes a shared copy and keeps its digest in the manifest
- **THEN** the check refuses it and names openXfactory as the place to change the file

#### Scenario: A copy is no longer needed
- **WHEN** the last family that needs a shared copy leaves openXmesh
- **THEN** the check refuses the copy until it is removed

### Requirement: Untested examples stay visible

The manifest SHALL name each example of a held family that no checker or test judges. The check SHALL
print their number next to the checker's result, so that a passing run does not look complete. Such an
example MAY become a case later. After the first copy of the family is merged, the check SHALL refuse a
pull request that adds an entry to this list. So a case SHALL NOT become an untested example, and a new
example SHALL be a case in openXfactory's list of cases.

#### Scenario: The checker passes
- **WHEN** the check reports a passing run for a family that has untested examples
- **THEN** it also prints how many examples are not judged

#### Scenario: A new example is not tested
- **WHEN** a pull request adds an example to a held family and lists it as not judged
- **THEN** the check refuses it
