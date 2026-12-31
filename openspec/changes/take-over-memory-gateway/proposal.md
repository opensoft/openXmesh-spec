# Take over the memory gateway contracts

Status: draft. Nothing has been copied or moved, and the owner has not approved it.

## Why

openXfactory is moving each group of shared contracts to the component that owns it. The approved
[move rules](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/move-contracts-to-components/design.md)
send the memory gateway to openXmesh, and it goes first, as the trial. It is a small group: 47 files
with one checker.

openXmesh is not ready for it yet. Its three repositories name no code owner, no check has to pass
before a merge, and nothing here runs the gateway's checker.

## What changes

- **Protect the three repositories.** Add a code owners file to each one, and a check that must pass.
- **Take an exact copy of the 47 files.** The contracts, examples and spec go to the spec leg. The
  checker and its reference code go to the code leg.
- **Change four places in the checker**, only so that it finds its files in two folders.
- **Keep registered copies of five openXfactory files** that the checker needs.
- **Run the checker here with openXmesh's own files only.** It must give the same output as in
  openXfactory.
- **Say openly what is not tested.** There are 80 examples: 23 files and 57 fixtures inside one of
  them. 21 are real test cases, and 2 are for checks that stay in openXfactory. The other 57 move with
  the note *not judged*, because nothing checks them today.

openXfactory stays the only home until it selects an openXmesh version that holds the files. That is a
separate openXfactory change with its own approval. The old paths keep working there until a later
breaking release.

The [file list](file-list.yaml) names every file with its digest. The [design](design.md) explains the
layout, the protection and the order. The [next steps](tasks.md) say what to do first.

## Not included

- **The memory gateway service.** openXmesh will build it later, as a change of its own. These files
  are its contract, and the reference code is only an example of the rules.
- **Any change to a rule, a schema or an example.**
- **The routing package.** Its content and its dependencies stay as they are.

## For the owner to decide

1. **Do the contracts really move here?** Two answers from the owner on 2026-12-30 disagree. The move
   rules, which the owner ratified, say yes. In a draft list of openXmesh's work, saved later that day,
   the owner's answer is that openXmesh builds the service and the contracts stay in openXfactory. This
   proposal follows the ratified rules. If the contracts stay, close this proposal and give the trial to
   another group.
2. **May the 57 untested examples move as they are?** The
   [move checks](https://github.com/opensoft/openXfactory/pull/1434) allow it when the proposal names
   each one. The [file list](file-list.yaml) does, in its last two parts.

## Capabilities

### New Capabilities

- `contract-families`: how openXmesh holds a contract family that openXfactory hands over.

## Impact

- **openXmesh-spec** gains 45 family files, three shared copies and a manifest that lists what it holds
  for each family.
- **openXmesh-code** gains the checker, the reference code, two shared copies and a separate lock file
  for tests with PyYAML. None of these goes into the published package.
- **openXmesh** gains a check that runs the checker on the selected legs.
- **openXfactory** changes only in its own later change.
- **Domain factories and install repositories** change nothing. They keep the paths of their pinned
  openXfactory release.
