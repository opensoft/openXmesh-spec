# Next steps

Each step marked **owner** is a decision of the owner. Every merge in these repositories or in
openXfactory, and every change of a repository's settings, also needs the owner's yes. Parts 1 and 2 can
start now. Part 3 waits for a release of openXfactory.

## 1. Agree

- [x] 1.1 **Owner:** decide whether the contracts move here. Yes, decided on 2026-12-31.
- [ ] 1.2 **Owner:** decide whether the 57 untested examples may move as they are. The question is in the [proposal](proposal.md#for-the-owner-to-decide).
- [ ] 1.3 Validate this change with the OpenSpec version that openXfactory pins, and open it for review.
- [ ] 1.4 **Owner:** ratify the exact revision. Then link this proposal from task 2.4 of `move-contracts-to-components` in openXfactory.

## 2. Protect the repositories

- [ ] 2.1 Add a code owners file to each of the three repositories, as the [design](design.md#protection) describes.
- [ ] 2.2 Show with a test pull request that a change to a protected file asks for the owner's review.

## 3. Copy

Start when openXfactory has published a release that registers the five shared files.

- [ ] 3.1 Take the 47 files and the five shared copies from that release. Compare them with the [file list](file-list.yaml), and update the list when openXfactory has changed a file since.
- [ ] 3.2 Add the files in the order that the [design](design.md#protection) gives, each with its source commit and digest. Say in the manifest and in the README of the spec leg that the family is a copy and not the official one.
- [ ] 3.3 Run the checker in the three repositories with Python 3.12, and compare its output with openXfactory's.
- [ ] 3.4 Show that the check refuses a changed family file, a missing file, a changed shared copy and a shared copy that no family needs.
- [ ] 3.5 **Owner:** make the new checks required, with a ruleset for each of the three repositories.

## 4. Land

This happens in openXfactory, in a change of its own.

- [ ] 4.1 Hand over the exact openXmesh version, the file list, the 21 cases and the five notes in the [design](design.md#what-openxfactory-does).
- [ ] 4.2 Read the list of files that the search does not find, as openXfactory's check prints it. Record in the [design](design.md#files-that-the-search-does-not-find) who read it.
- [ ] 4.3 **Owner:** approve the landing in openXfactory. From then on, the files are edited only here.
- [ ] 4.4 Say in the manifest and in the README of the spec leg that the official home is now here.

## 5. Learn from the trial

- [ ] 5.1 Write down what the trial cost and what was missing in the move rules, before the next group moves.
- [ ] 5.2 Propose the memory gateway service as a new change. Start with the 49 described situations that nothing tests yet.
