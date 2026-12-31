---
id: S-10
title: Day-to-day operations with Jenkins
summary: Run the everyday eax work from a browser: Jenkins' pipelines for the status, a backup, a restart, getting an administrator back in and the smoke test.
---

## What you will do

Start Jenkins beside EA Explorer, sign in, and do a day's looking after from the browser: the status, a backup, the
smoke test, a restart, and getting an administrator back in. Each pipeline runs one eax command, exactly as S-09
types it, and keeps its output.

## Before you start

- The full EA Explorer (S-01) running, and S-09 done: Jenkins runs the same commands.
- A command window on its machine, in its folder, once, to start Jenkins (S-09 says how a command starts on your
  system).
- The installation's name: the pipelines that stop or replace things ask you to type it.
- No starting file.

## Steps

### Start Jenkins and sign in

1. On the machine: `eax jenkins up`. Jenkins starts in its own stack, beside EA Explorer, with a small agent on the
   machine that runs each command. The first start installs its plugins and takes a few minutes. At the end it
   prints Jenkins' address and its own account (jenkins-admin) with its password, on the screen only.
2. Open the address in a browser (http://127.0.0.1:8088 on the machine itself) and sign in with that account. Keep the
   password in your password manager.
3. Two folders are listed. **EA Explorer: <your installation>, admin tasks** holds the everyday tasks, in folders of
   their own: Start and stop, Status and error codes, Get back in, Certificates, Backup and DR, Settings and Upkeep.
   **EA Explorer: <your installation>, every command** holds one pipeline for every eax command.

### Run a pipeline

4. Open the admin tasks, then Status and error codes, then **status**. Press Build with Parameters, leave
   EAX_PROBE empty, and press Build.
5. The run appears under Build History. Open it, then Console Output: the same lines `eax status` prints in S-09. It
   ends with a test report: passed when the command ended with 0.
6. **problems** lists only the problems. **error-code** takes a code (EAX-AUTH-001), an area (BAK) or a word in CODE
   and says what it means and what to do.

### A backup and its check

7. Backup and DR, **backup-now**: TAG `before-change`, then Build. When it is done, **backups** lists it.
8. In every command, **check-backup**: type `before-change` in arg0 (the field takes what follows `eax check-backup`),
   then Build. The run passes when every file of the backup checks out.

### The smoke test and a restart

9. Upkeep, **smoke-test**: Build. In a few minutes every role has signed in and every area has answered; the run
   passes.
10. Start and stop, **restart**. It stops EA Explorer and starts it again, so it asks for the installation's name in
    CONFIRM. Type it exactly, then Build. A wrong or empty name is refused and nothing happens.
11. **diagnostics** (in Upkeep) makes the report to send when asking for help, as `eax diag` does.

### Get an administrator back in

12. Get back in, **admins**: the administrators and whether each is enabled.
13. **admin-unlock** with USER the administrator's user name: their account enabled again after wrong passwords.
14. **admin-reset-password** with USER: a temporary password, shown once in that run's Console Output. It asks for the
    installation's name first. They change the password at the next sign-in.

### Keep Jenkins in step

15. After every EA Explorer update, on the machine: `eax jenkins pipelines`. New commands get their pipelines.
16. `eax jenkins status` says whether Jenkins and the agent run, and the address. `eax jenkins down` stops both and
    keeps every run's history.

## Check your work

- The runs of status, backup-now, check-backup and smoke-test are listed and passed, each with its Console Output.
- The restart ran only after the installation's name was typed in CONFIRM.
- After `eax jenkins down` and `eax jenkins up`, the earlier runs are still listed.

## If something goes wrong

- **Jenkins does not answer after eax jenkins up.** It says why in its own words; all of its start is in
  work/jenkins/start.log on the machine.
- **A run fails at once and says the agent cannot be reached.** On the machine: `eax jenkins status`, then `eax jenkins
  up` again.
- **A pipeline is missing.** EA Explorer was updated since Jenkins was started: `eax jenkins pipelines`.
- **The restart says the name is wrong.** CONFIRM must be the installation's name exactly, as the pipeline's
  description shows it.

## What next

S-04 and S-05: backups, restores, the DR drill and upgrades, each of which has its pipeline too. To read more:
[[run-the-self-test]], [[back-up-now]].
