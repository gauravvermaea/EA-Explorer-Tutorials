---
id: S-04
title: Back up, restore and a disaster recovery drill
summary: Take a backup, check it, restore it, keep a DR pack off the machine, and prove recovery with a restore drill.
---

## What you will do

Take a backup, check it, restore from it, make a DR pack to keep off the machine, and run a restore drill. A backup
you have never restored is a hope, not a backup.

## Before you start

- The full EA Explorer (S-01), as a System Admin, and a command window in its folder on the machine.
- A folder outside the EA Explorer folder for the DR pack (another disk, or a share), with room for a full backup.
- No starting file.

## Steps

### A backup, checked

1. Open **System Admin > Backups and recovery > Backups** and press **Back up now**. It runs in the background; the
   list shows it when it is done. On the machine the same is `eax backup before-the-tutorial` (the tag names it).
2. On the machine: `eax backups before-the-tutorial` lists it; `eax check-backup before-the-tutorial` opens every file
   in it and checks its fingerprint. It ends with 0 when all is right. It reads only; nothing changes.
3. Set a schedule: on the **Backups** tab, a kind's **Change...**: the time and how many to keep. **Save**.

### A restore

4. Make a small change you will see go away: add an entity called **Restore tutorial** to any model.
5. On the machine: `eax restore before-the-tutorial --what full`. It lists what it will put back and asks you to type
   RESTORE. A backup of the state now is taken first, so a restore can itself be undone.
6. Open EA Explorer again: **Restore tutorial** is gone; what was there before the backup is back.
   **System Admin > Backups and recovery > Restores** shows the restore and its log.

### A DR pack and a drill

7. `eax dr-pack D:\dr-packs\tutorial`: a full backup, the version, the settings file and the code, each with a
   checksum, and the fingerprint of every table and file. It holds every password: keep it safe, away from this
   machine.
8. The drill proves it: on Windows `dr\eax-drill.ps1 -Install C:\EA-Explorer -Dr C:\EA-dr -Temp C:\EA-dr-temp
   -SmokeAfter -Strict -ThenBack`; on Linux `bash dr/eax-drill.sh --install /srv/ea-explorer --dr /srv/ea-dr --temp
   /srv/ea-dr-temp --smoke-after --strict --then-back`. It takes a backup, builds a copy beside the installation,
   restores it, signs in, compares every table and file, runs the smoke test on the copy, then starts the installation
   again. Note the time it took: that is your time to recover.
9. On a new machine, the DR pack becomes EA Explorer again: `dr\eax-dr.ps1 -Pack D:\dr-packs\tutorial -Install
   C:\EA-Explorer` (Linux: `bash dr/eax-dr.sh --pack /srv/dr-packs/tutorial --install /srv/ea-explorer`). It checks
   the pack, builds EA Explorer from the pack's own code and compares every table and file with the pack.

## Check your work

- `eax check-backup before-the-tutorial` ends with 0.
- The restore took **Restore tutorial** away.
- The drill's report (work/tests/drill-<time>/) says the restore, the sign-in, the comparison and the smoke test passed.

## If something goes wrong

- **A check fails.** It says which file: take a new backup and check that one.
- **The restore stops.** Nothing live changes until all is restored cleanly; read `eax restore-log <id>` and run it
  again once put right.
- **The drill fails.** Its report says the step; the installation is started again either way.

## What next

S-05 upgrades, with a DR pack made first. To read more: [[back-up-now]], [[check-a-backup-restores]],
[[set-a-backup-schedule]], [[restore-everything]], [[make-a-dr-pack]], [[run-a-restore-drill]], [[run-the-lifecycle-test]].
