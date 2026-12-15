---
id: S-05
title: Upgrade and roll back
summary: Upgrade to the next release the safe way (a DR pack first, the DR check, the smoke test after), and know the way back: the DR pack.
---

## What you will do

Move the installation up one release the safe way: a DR pack first, then `eax upgrade` (the DR check, the upgrade,
the smoke test after). If it goes wrong, the way back is the DR pack you made first.

## Before you start

- The full EA Explorer (S-01), as a System Admin, and a command window in its folder; a newer release published.
- A folder outside the EA Explorer folder for the DR pack (S-04).
- No starting file.

## Steps

1. Open **System Admin > Tools > Updates**: the version installed and the releases above it, each with
   its notes. Read the notes. On the machine: `eax update --status`.
2. Make the way back first: `eax dr-pack D:\dr-packs\before-upgrade`.
3. Upgrade: `eax upgrade`. It reads the version installed, offers the next release only (one release at a time) and
   asks you to type YES. Then: the DR check (a copy restored beside the installation and smoke-tested), the upgrade
   (its own pinned backup, the maintenance page, the release's files and images, its database scripts), and the smoke
   test on the upgraded installation.
4. Several releases behind: `eax upgrade latest` goes through each release in turn, the DR check once and the test
   once.
5. No internet: `eax upgrade --pack D:\packs\eax-release-<version>`, from a release pack (S-01).
6. On Windows the update runs in the same PowerShell window; leave it open until it ends.
7. When it is done, check **Health** and the version at the top left of every screen.

## If it goes wrong: the way back is the DR pack

- **Going back.** Restore the DR pack from step 2 into a new folder:
  `dr\eax-dr.ps1 -Pack D:\dr-packs\before-upgrade -Install C:\EA-Explorer-back` (Linux: `bash dr/eax-dr.sh --pack
  /srv/dr-packs/before-upgrade --install /srv/ea-explorer-back`). It checks the pack, builds the release before from
  the pack's own code, restores it and compares every table and file with the pack: the release before, with its data
  as it was when the pack was made. This is the way back every full test proves; work done since the pack is lost.
- **The upgrade itself fails.** It stops and asks ROLLBACK or LEAVE: type LEAVE, look at it, and either try again with
  `eax update --retry` or go back from the DR pack as above.
- **The smoke test fails after the upgrade.** The upgrade stays; read the test's report in work/tests/ and decide:
  put it right, or go back from the DR pack.

## Check your work

- The installation runs the newer release; **Health** is green.
- The upgrade's report (work/tests/upgrade-<time>/report.md) shows every step passed.
- You have a DR pack of the release before, and you know how to restore it.

## What next

S-06 diagnoses. To read more: [[update-to-a-new-release]], [[roll-back-an-update]], [[update-on-windows]],
[[upgrade-from-a-release-pack]], [[test-upgrades-from-older-releases]].
