---
id: S-04
title: Back up, restore and a disaster recovery drill
summary: Take a backup, check it restores, set a schedule, and run a restore drill.
---

## What you will do

Take a backup, prove it restores, set the schedule, and run a restore drill: a backup you have never restored is a hope, not a backup.

## Before you start

- The full EA Explorer (S-01), as a System Admin, and access to the machine.
- No starting file.

## Steps

1. Open **System Admin > Backups**, **Back up now**, tag **before the tutorial**. It runs in the background.
2. On the machine: `eax verify`. Read the result: each database and the files compared.
3. Open a kind's schedule: set the time and how many to keep. **Save**.
4. Open **System Admin > Disaster recovery**, **Restore drill**, pick your backup. Read the report; look at the restored copy it leaves running.

## Check your work

The backup verifies, the schedule is set, and the drill's report says the restore worked.

## If something goes wrong

- **Verify fails.** It says which part: take a new backup and verify again.

## What next

S-05 upgrades. To read more: [[back-up-now]], [[check-a-backup-restores]], [[set-a-backup-schedule]], [[run-a-restore-drill]].
