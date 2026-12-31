---
id: S-09
title: Day-to-day operations from the command line
summary: The eax commands a system administrator uses every day: is it well, what went wrong, back it up, get someone back in, tidy up, stop and start.
---

## What you will do

Look after a running EA Explorer from the command line for a day: check it is well, read what went wrong, take and
check a backup, get an administrator back in, tidy up, and stop and start it without losing anything.

## Before you start

- The full EA Explorer (S-01) running, and a command window on its machine, in its folder.
- Where you type a command, and how it starts:
  - Windows, in PowerShell in the EA Explorer folder: `.\eax <command>`.
  - Linux, in a copy of the code: `./eax.sh <command>`.
  - Linux, installed from the deploy repository: `./eax <command>`, or `./eax shell` and then `eax <command>` (the
    prompt says `eax:`; `exit` leaves).
- Below, every command is written as `eax <command>`: put your own start in front of it.
- No starting file.

## Steps

### Is it well?

1. `eax help` lists every command by group; `eax help backup` shows one command in full, with examples. Nothing
   changes.
2. `eax status`. The first line is the release and its build, as at the top left of the screens. Then every
   container, the disks (Docker's disk, the work and backups folders, this computer's drive), then every problem with
   its error code and what to do.
3. `eax status problems` shows only the problems. When a problem has a code, `eax errors <the code>` says what it
   means, its usual cause and what to do. `eax errors BAK` lists every backup code.
4. `eax url` prints the addresses to open. Open EA Explorer and look at the dot in the top bar.
   **System Admin > Running > Health** shows the same parts as `eax status`.

### Something went wrong

5. `eax logs api` follows the API's log as it is written. Press Ctrl+C to stop following: nothing is stopped. `eax
   logs` follows every container.
6. When something is stuck: `eax restart`. It stops EA Explorer and starts it again and keeps all the data. Each step
   writes its own log in work/logs.
7. When you need help: `eax diag`. It saves one report (versions, memory and disk, every container's state, the last
   300 log lines of each, passwords masked) into this run's log: send that file.

### Backups, day to day

8. Before you change anything: `eax backup before-change`. The word after backup is its tag. The maintenance page is
   on while it runs.
9. `eax backups before-change` lists it. `eax check-backup before-change` opens it, checks every file's fingerprint
   and ends with 0 when all is right. It only reads.
10. `eax app-backup month-end` backs up every model and project, with their documents. Its last lines say the run's
    name.
11. `eax schedule list` shows what runs by itself. To add a nightly backup: `eax schedule add "Nightly backup" --at
    01:30 -- backup nightly`. The same schedules are on **System Admin > Tools > Command centre**.

### Get an administrator back in

12. `eax access admins` lists the administrators and whether each is enabled.
13. An administrator locked out after wrong passwords: `eax access unlock <their user name>`.
14. A forgotten password: `eax access reset-password <their user name>`. A temporary password is shown once, on the
    screen; they change it at the next sign-in.
15. `eax logins --admins` shows the admin accounts and their passwords, on the screen only. On a server it asks you
    to type YES first. Keep them in your password manager.

### Tidy up

16. `eax db check` says what needs doing in every database, in plain words. The nightly tidy does it by itself.
17. `eax jobs` lists the background jobs: what runs, what waits, what is stuck.
18. `eax logs clean --older-than 30` deletes the kept logs older than 30 days, after asking.
19. `eax update --status` shows the installed release, any update running and the history. `eax images` says whether
    newer images are published. Neither changes anything.

### Stop and start

20. Before you shut the machine down: `eax stop`. Every database, document, setting and backup is kept.
21. `eax up` starts it again and carries on where it left off. `eax up --wait-all` waits until every part is up.
22. After any change, `eax test smoke`: every role signs in and every area answers, in a few minutes. It makes its own
    test data and removes it.

## Check your work

- `eax status problems` lists no problem, or each one with a code you have looked up with `eax errors`.
- `eax check-backup before-change` ended with 0.
- `eax schedule list` shows the nightly backup.
- After `eax stop` and `eax up`, everything you made before is still there, and `eax test smoke` passed.

## If something goes wrong

- **The command is not recognised.** You are not in the EA Explorer folder, or you used another system's start: see
  Before you start.
- **It says Docker is not running.** Start Docker (Docker Desktop on Windows), wait a minute, then the command again.
- **It asks you to type YES, RESTORE or the installation's name.** Type it exactly as asked. Nothing happens until
  you do.
- **Never use cleanup, clean-run or clean-restart** to put a problem right on a real installation: they delete the
  data. `eax help cleanup` says so in its first line.

## What next

S-10 does the same from Jenkins, with a click. To read more: [[see-the-health-of-every-part]], [[read-the-logs]],
[[back-up-now]], [[run-the-self-test]].
