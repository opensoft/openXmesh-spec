# Design

## Layout

Paths below each leg are the same as in openXfactory, so a reader finds a file at once and the
examples can name each other as before.

| Where | What | Files |
| --- | --- | --- |
| `spec/contracts/memory-gateway/` | 18 schemas, the word list and a README | 20 |
| `spec/examples/memory-gateway/` | 23 examples and a README | 24 |
| `spec/openspec/specs/memory-gateway/spec.md` | The requirements | 1 |
| `code/scripts/validate-memory-gateway.py` | The checker | 1 |
| `code/xfactory/memory_gateway.py` | Reference code that the checker runs | 1 |
| `spec/contracts/domain-ontology/` | Shared copies, not owned here | 3 |
| `code/scripts/` | Shared copies, not owned here | 2 |

The spec file is copied straight to its place. Finishing this OpenSpec change must not rewrite it, so
this change adds only the rules for holding a family.

The move rules estimated 49 files for this group. The [file list](file-list.yaml) is the exact count:
47 move. A test and two documents of openXfactory that are about the gateway stay there.

A new manifest, `spec/contracts/manifest.yaml`, holds what the checks need:

- each family file with its source commit and digest, and whether the family is still a copy or has
  its official home here. The checks read this state
- the five shared copies, as used here and owned by openXfactory, in the form that openXfactory's
  `neutral-product-pin` requirements give
- the examples that are not judged

It is outside the family's folders, because every file in those must be one that moves. The family's own
README stays an exact copy, so the note that it is a copy goes in the manifest and in the README of the
spec leg.

The reference code keeps its import name, and the wheel does not include it. The code leg adds its own
one-line `xfactory/__init__.py`. Without it, Python takes openXfactory's `xfactory` package whenever that
is on the path too, and the check would quietly test the old copy.

## The checker

The checker expects everything in one folder. Here the contracts are in the spec leg and the code is
in the code leg, so four lines change. The [file list](file-list.yaml) gives the exact old and new
lines.

The path to the spec leg is fixed. The shape rules prefer the variable `CONTRACTS_DIR` where the
assembly sets it, but this assembly does not, and a wrong value would check other files.

The spec needs no change: the two places where it names openXfactory are about a document and a script
that stay there.

I tested this layout outside the repositories, with the family at openXfactory `2fa9a3002`:

| Test | Result |
| --- | --- |
| Normal run | Same output and exit code |
| Each of the 44 contract and example files deleted, then emptied | Same exit code and full output in both places, 88 of 88 |
| Each of the 23 example files damaged once | Same answer in both places. 15 are refused, 8 are not noticed |
| Each of the five shared copies removed, one at a time | The checker fails each time, so all five are needed |

Only folder names differ: an error that shows a full path has `spec/` or `code/` in it here. The tests
used Python 3.14 and the package versions that openXfactory pins. The normal run also gave the same
output with Python 3.12, which the openXmesh checks use.

## What is tested and what is not

A case counts only when the checker works out the answer. This was measured, not estimated:

- **15 example files** are accepted, and a damaged copy of each is refused.
- **6 packets** inside the fixture list are refused, each for its own reason.
- **2 fixtures** belong to the ontology checks, which stay in openXfactory. Today these run only when
  someone starts them by hand.
- **57 examples are not judged**: 49 fixtures that only describe a situation, and 8 files that the
  checker does not check.

The proposal for the move checks estimated 60 untested examples. Three of those turned out to be
tested: they are checked against a schema, which an emptied file does not show.

An untested example is not a mistake in the example. It means that nobody would notice if it became
wrong. The service that openXmesh builds later is the natural place to turn many of the 49 into real
tests.

## Protection

The rulesets already ask for a code owner's review, but no repository has a code owners file, so the
rule does nothing. No status check is required either.

| Repository | The code owners file names the owner for | Required check |
| --- | --- | --- |
| openXmesh-spec | `.github/`, `contracts/`, `examples/` and `openspec/specs/memory-gateway/` | The checker, with the code leg at a named commit |
| openXmesh-code | `.github/`, `scripts/`, `xfactory/` and the lock files for tests | The checker, with the spec leg at a named commit |
| openXmesh | `.github/`, `contracts/`, `scripts/`, `.gitmodules`, `project.yaml` and both legs | The checker on the selected legs, and the existing pin check |

`.github/` holds the code owners file itself. In openXmesh, the other files say where the legs come from
and how the pins are checked. openXmesh merges nothing automatically, so the code owner's review protects
the spec as well as openXfactory's review floor does today.

The code of the new check is in the `scripts/` folder of the code leg. In all three repositories, the
check runs the checker, prints how many examples are not judged, and refuses:

- a shared copy that differs from its digest in the manifest, that is not listed, or that no family needs
- shared copies from more than one release
- a missing family file, and a file in the family's folders that the manifest does not name
- until the move lands, a family file that differs from its digest in the manifest
- after the first copy, a new entry in the list of examples that are not judged
- a leg, a file or a tool that it cannot read. The existing pin check passes with a warning when it
  cannot fetch the legs. The new check must fail.

The check cannot see that somebody changed a file and its recorded digest together. The code owner's
review covers that, and openXfactory compares the copies again when it selects a version.

The code owner's review comes from rulesets for the whole organization. A required check needs a ruleset
for each repository. Administrators of the organization can bypass both, as they can for openXfactory
today.

Each leg's check names the exact commit of the other leg, because a moving branch could turn a check red
or green without a change here. Two legs cannot name each other's last commit, so the first copy goes
in this order:

1. A pull request in the spec leg adds the files.
2. A pull request in the code leg adds the checker and a check that names the commit of step 1.
3. The pull request in the spec leg gets its check, which names the commit of step 2.
4. Both merge with a merge commit, so that the named commits stay. Then the assembly selects both.

A later change that needs both legs uses the same order. The required checks are switched on after the
first copy.

## What openXfactory does

These belong to openXfactory and are not decided here. The move cannot land without them.

| Condition in the approved rules | Today |
| --- | --- |
| Every file of the group has its own digest in the manifest | No. The manifest has one entry for the folder and one for the checker, without digests |
| The shared files are registered for this family | Four of the five are in [PR 1430](https://github.com/opensoft/openXfactory/pull/1430), not merged. The fifth, `contracts/domain-ontology/core/package.yaml`, has a digest, but its entry does not name this family |
| A release lists the shared files | No release lists any of the five. The first release under the new release rules will |
| The ontology checks run the two fixtures that they keep | No. No workflow or test runs them. `scripts/validate-domain-ontology.py` also fails today, because it needs a file that moved to openXdox. That must be fixed first |
| The release rules allow files in a component | [Approved](https://github.com/opensoft/openXfactory/pull/1431), not built |
| The move checks exist | [Approved](https://github.com/opensoft/openXfactory/pull/1434), not built |
| The check of component selections must pass before a merge | Not required yet |
| No other open change edits the gateway's spec | Met on 2026-12-31. Check again before landing |

The openXfactory change that lands the move will hold the official file list, the list of cases and the
small program that runs them. It needs to know these things:

- **Keep the old spec until the breaking release**, as an old copy like the contracts. One test in
  openXfactory reads it there, together with openDox. In a trial without the spec, only that test
  lost its input. The other tests that I compared gave the same results.
- **Count `xfactory/` as a shared folder** in the search for missing files. Other groups keep code in it.
- **Domain factories name the old path** `openxFactory/contracts/memory-gateway` in their own files,
  and the starter for new factories writes it. That is correct until the breaking release. Then the
  changelog must give the new name.
- **The review floor is a copy.** `contracts/review-lane-floor-snapshot.yaml` names the old spec, and
  another repository generates it. The move rules ask to regenerate it there with each move. It stays
  right as long as the old spec stays.
- **Four more things use old paths**: the nightly health check, the semantic context tests, the openDox
  test above and the ontology checker. The ontology checker needs seven files in
  `contracts/memory-gateway/`, because the core ontology names them. All four change when the old files go.
- **One list for the family.** [PR 1430](https://github.com/opensoft/openXfactory/pull/1430) adds
  `tests/shared_contract_tools/families.yaml`, which counts the openDox test above as a file of this
  family. Here it stays. The new file list must take over those rows.

## Files that the search does not find

The move checks will print every spec and shared contract file that does not mention the family, and
somebody must read that list. Claude, which wrote this draft, read it by hand on 2026-12-31 for
openXfactory `2fa9a3002`: 127 files, by name, and every line about memory in the 13 files that have one.
None belongs to the gateway. The list must be read again when the check exists.

## Undo

Before the move lands, delete the copies here. Nothing else depends on them. After it lands,
openXfactory can take the group back with the owner's approval, as long as the old paths still exist.

## Risks

- **Two copies differ.** Until the move lands, a fix in openXfactory must be copied here again. Take
  the copy late, close to the landing.
- **The trial shows a flaw in the move rules.** That is its purpose. Change the rules in openXfactory
  first, not here.
- **Other work in these repositories.** Adding a required check affects every open pull request. Agree
  on the day with whoever has work in progress.
